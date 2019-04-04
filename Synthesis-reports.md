All the results are based on AMS 0.18 um CMOS technology library.

**Synthesis results for router with Credit-based flow control (without Virtual Channel):**

|               | Combinational | Sequential | Total   |
|---------------|---------------|------------|---------|
| Arbiter_in    | 598          | 194       | 793    |
| Arbiter_out   | 508          | 194       | 702    |
| Allocator     |              |           | 9268   |
| LBDR          | 968          | 324       | 1292   |
| XBAR          | 2334         | 0         | 2334   |
| FIFO one-hot  | 5156         | 8893      | 14049  |
| Router 32-bit | 48994        | 48686     | 97680  |

**Synthesis results for router with Credit-based flow control (with Virtual Channel):**

|               | Combinational | Sequential | Total   |
|---------------|---------------|------------|---------|
| Arbiter_in    |          |       |    |
| Arbiter_out   |          |       |    |
| Allocator     |              |           |   |
| LBDR          |          |       |   |
| XBAR          |         |          |   |
| FIFO one-hot  |         |      |  |
| Router 32-bit |        |     |  |