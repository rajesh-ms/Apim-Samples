# Demo Script: APIM Load Balancing & Circuit Breaking

**Duration**: ~15 minutes (including deployment)
**Prerequisites**: A deployed infrastructure (recommended: `apim-aca` or `afd-apim-pe`)

---

## Opening (1 minute)

> "Today I'm going to show how Azure API Management handles load balancing across multiple backends using **backend pools** with priority and weight-based routing, combined with **circuit breakers** and **retry policies**. This is a pattern you'll commonly need when distributing traffic across LLM endpoints, microservices, or any backend that enforces rate limits."

### Key message

APIM's built-in backend pools eliminate the need for external load balancers between APIM and your backends. You configure priority, weight, and circuit-breaker behavior declaratively - no custom code required.

---

## Part 1: Architecture Walkthrough (2 minutes)

Open **the Azure portal** or refer to the architecture diagram.

### Talking points

- We have a single **Azure Container App** running a mock Web API that simulates rate-limited backends (returns 429 after 5 requests per endpoint).
- Three **APIM backends** each point to a different endpoint on this container app (`/api/0`, `/api/1`, `/api/2`), simulating three independent services.
- Four **backend pools** combine these backends with different routing strategies:

| Pool | Strategy | Backends |
|------|----------|----------|
| Prioritized | Priority-based failover | Backend 1 (P1), Backend 2 (P2) |
| Weighted 50/50 | Equal distribution | Backend 1 (W50), Backend 2 (W50) |
| Weighted 80/20 | Skewed distribution | Backend 1 (W80), Backend 2 (W20) |
| Prioritized + Weighted | Priority with weighted failover | Backend 1 (P1), Backend 2 (P2, W50), Backend 3 (P2, W50) |

> "Think of priority as 'prefer this backend first' and weight as 'once you're at this priority level, split traffic this way'. Circuit breakers automatically mark a backend as unhealthy when it returns 429 or 503."

---

## Part 2: Policy Deep Dive (2 minutes)

Open the file `aca-backend-pool-load-balancing.xml` in the editor.

### Talking points

```xml
<set-backend-service backend-id="{backend_id}" />
```

> "This single line routes the request to a backend pool. APIM handles all the priority/weight logic for you."

```xml
<retry count="{retry_count}" interval="0" first-fast-retry="true"
       condition="@(context.Response.StatusCode == 429 || context.Response.StatusCode == 503)">
    <forward-request buffer-request-body="true" />
</retry>
```

> "The retry policy in the backend section is where the magic happens. When a backend returns 429 or 503, APIM retries immediately on the **next available backend in the pool** - not the same one. The circuit breaker has already marked the failing backend as unhealthy."

Key points to emphasize:

- `first-fast-retry="true"` - first retry happens immediately, no delay
- `buffer-request-body="true"` - ensures the request body is preserved across retries
- `retry count` = number of backends minus 1, so all backends get tried before giving up

Then open `aca-backend-pool-load-balancing-with-429.xml` and highlight the `on-error` section:

```xml
<choose>
    <when condition="@(context.Response.StatusCode == 503)">
        <set-status code="429" reason="Too Many Requests" />
    </when>
</choose>
```

> "When all backends in a pool are exhausted, APIM returns a 503. This enhanced policy converts that to a proper 429 with the Retry-After header from the backend passed through. This gives API consumers a clear, actionable signal."

---

## Part 3: Deploy the Sample (3 minutes)

Open `create.ipynb` in VS Code.

### Steps

1. **Cell 1 (Markdown)**: Briefly note the init cell heading.

2. **Cell 2 (Initialize Variables)**: Point out the user configuration:
   > "I'm targeting the `apim-aca` infrastructure at index 1. Notice the five APIs we define - each one maps to a different backend pool configuration. The policy XML files are loaded and parameterized with the correct backend pool ID and retry count."

3. **Cell 3 (Deploy)**: Run this cell.
   > "The `deploy_sample()` method handles everything: it validates the infrastructure exists, deploys the Bicep template which creates the container app, three backends, four backend pools, and five APIs. This takes about 2 minutes."

   While waiting, you can scroll through the Bicep file (`main.bicep`) and point out:
   - The `webapi429` container image simulating rate-limited backends
   - The four backend pool modules with their priority/weight configurations
   - How the API modules reference the backend pools through policies

---

## Part 4: Live Test Execution (4 minutes)

### 4a. Run the Verification Cell (Cell 4)

> "We're going to fire requests at all five load balancing configurations and see how APIM distributes them."

Run the verification cell. While it executes, narrate:

1. **Prioritized (15 requests)**: "Backend 1 has priority 1, Backend 2 has priority 2. Watch how all requests go to Backend 1 first. After it's exhausted at 5 requests, traffic fails over to Backend 2."

2. **Weighted Equal 50/50 (15 requests)**: "Both backends have the same priority and equal weight. Traffic alternates evenly between them."

3. **Weighted Unequal 80/20 (15 requests)**: "Same priority, but Backend 1 gets 80% of traffic and Backend 2 gets 20%. You'll see the skew in the results."

4. **Prioritized + Weighted (20 requests)**: "This is the most interesting one. Backend 1 is priority 1. Once it's exhausted, Backends 2 and 3 share the load equally at priority 2."

5. **Prioritized + Weighted with 500ms sleep (20 requests)**: "Same configuration, but we add a 500ms delay between requests. This gives exhausted backends time to recover, so you'll see them come back into rotation."

### 4b. Run the Charts Cell (Cell 5)

> "Let's visualize those results."

Walk through each chart:

- **Prioritized**: "Clear handoff from Backend 1 to Backend 2 after exhaustion."
- **Weighted 50/50**: "Even distribution until both exhausted."
- **Weighted 80/20**: "Skewed distribution matching the 80/20 weight configuration."
- **Prioritized + Weighted**: "Priority 1 backend handles first 5 requests, then weighted distribution kicks in."
- **Prioritized + Weighted with sleep**: "Notice how the sleep allows backends to recover - you see traffic cycling back to previously exhausted backends."

### 4c. Run the 503-to-429 Cell (Cell 6)

> "Finally, let's test the enhanced error handling. When all backends in the pool are exhausted, instead of a generic 503, we return a 429 with a Retry-After header. This is critical for API consumers who need to implement proper backoff strategies."

Point out:
- Some requests succeed (200), some return 429
- Every 429 response includes a `Retry-After` header
- Non-429 responses do not have that header

---

## Part 5: Real-World Applications (2 minutes)

### Talking points

- **LLM/OpenAI load balancing**: "This exact pattern is used to distribute requests across multiple Azure OpenAI endpoints. Each endpoint has TPM (tokens per minute) limits - circuit breakers ensure you fail over to the next available endpoint automatically."

- **Microservice resilience**: "For microservices behind APIM, priority-based routing gives you active/passive failover without any code changes. The standby backend only receives traffic when the primary is unhealthy."

- **Cost optimization**: "Use weighted routing to send most traffic to a cheaper/faster backend while keeping a premium backend as overflow. The 80/20 pattern is ideal for this."

- **Graceful degradation**: "The 503-to-429 conversion with Retry-After headers gives your API consumers the information they need to implement proper retry logic, rather than hammering an already-stressed system."

---

## Closing (1 minute)

> "To summarize: APIM backend pools give you declarative load balancing with priority, weight, and circuit breaking. Combined with retry policies, you get resilient routing across backends without writing custom middleware. The 429 error handling pattern ensures your API consumers always get actionable feedback. All of this is configured through Bicep and XML policies - fully infrastructure-as-code."

### Suggested follow-up questions from the audience

- "How does the circuit breaker decide when a backend is healthy again?" (Time-based recovery, configurable on the backend pool)
- "Can you mix prioritized and weighted backends in production?" (Yes, the prioritized + weighted pool demonstrates exactly this)
- "What happens if all backends are down?" (APIM returns 503, or 429 with the enhanced policy)
- "How does this compare to Azure Front Door load balancing?" (APIM operates at the API level between gateway and backend; AFD operates at the edge between client and gateway - they're complementary)
