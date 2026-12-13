# Lucky One ATM — Queueing Calculator & Simulation

C# (ASP.NET Core, .NET 10) backend · HTML/CSS/JavaScript frontend. Run with `dotnet run`.

## Two separate tools (big switch at the top)
**Queueing Calculator** — choose M/M/1, M/G/1, G/G/1, M/M/c, M/G/c or G/G/c and enter only inter-arrival and
inter-service (mean or rate). Variances appear only on G sides, servers only on c models. Output: L, Lq, W, Wq, ρ
with a Seconds / Minutes / Hours switch.

**Simulation** — choose the model, the discipline (FIFO, Priority Preemptive, Priority Non-preemptive) and the same values.
Probability tables (probability, cumulative probability, random-number range) are built until the cumulative
probability reaches 1.0000; random numbers then generate the customers. Output: simulation table, averages,
Future Event List with step-by-step replay, Gantt chart and graphs.
