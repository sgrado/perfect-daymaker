# Perfect Daymaker

**API integration · Application design · Western University**

I built Perfect Daymaker in my second year to bring information from multiple APIs into a single day planner. The programming challenge was deciding how to present information from separate services as one useful plan.

## How the pieces fit together

```mermaid
flowchart TD
  A["Day planning request"] --> B["Perfect Daymaker"]
  B --> C["External API"]
  B --> D["Another external API"]
  C --> E["Combine information for the day"]
  D --> E
  E --> F["Day plan"]
```

## How I would test the next version

The first failure I would simulate is a slow service. If one provider times out, someone planning their day could still use the information that arrived.

| Test case | Behaviour I would look for |
| --- | --- |
| Both services respond | Display one plan with results from both sources. |
| One service times out | Show the available information and identify the missing part. |
| A service returns an empty result | Distinguish an empty result from a connection failure. |

*Course project · AISE 2251*

---

[More projects by Sofia Grado](https://github.com/sgrado)
