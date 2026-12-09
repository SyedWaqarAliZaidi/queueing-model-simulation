# Lucky One ATM Queue Simulator

Discrete-event queue simulator for the Lucky One food-court ATMs. C# (ASP.NET Core, .NET 10) backend · HTML/CSS/JavaScript frontend.

## Run
    dotnet run
Open the address printed in the console (e.g. http://localhost:5000).

## Flow
1. **Setup** — Stochastic simulation or Manual data entry · queueing model · time unit (seconds / minutes / hours) ·
   arrival and service distributions (Exponential, Deterministic, Normal, Poisson, Uniform) as Mean or Rate ·
   stop by simulation time, number of customers, or both.
2. **Simulation** — Future Event List, one-event Step or Run to end, live ATM status, Gantt chart,
   average waiting time, queue length, waiting-time histogram and ATM utilization.

## Models
M/M/1 · M/G/1 · G/G/1 · M/M/c · M/G/c · G/G/c · Priority (Preemptive) · Priority (Non-preemptive) · Auto-detect.
Results are shown in the unit chosen on the setup page. For non-priority models the exact or approximate
steady-state values are shown next to the simulated ones.

## Code
`wwwroot/index.html` (UI and simulation engine) · `Program.cs`, `Analyzer.cs`, `Distributions.cs` (analytic results API) · `LICENSE` MIT
