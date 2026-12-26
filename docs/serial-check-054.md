# A first cantilever run with AgentFEM 0.5.4

The adapter and solver have separate versions. This check used the released
**agentfem-mcp 0.1.0** over local stdio with Python MCP SDK 2.2.0, Python 3.11
and **AgentFEM 0.5.4** on macOS. It exercised one serial template, not every
solver, operating system or AI client.

## Try it

Connect the [adapter](../README.md#bring-it-to-life) to a working AgentFEM
installation. Use a fresh folder inside an approved project root.

> Create a project called beam from the static-solid template. Leave the
> generated case unchanged. Check it and run it once with one rank. Report
> the job ID, the largest absolute displacement component in mm, the vertical
> load and reaction, and the recorded verification status.

For a protocol-level check, use `describe_system`, then `create_project` and
`validate_project`. The check did not execute the model. Use `submit_run`
with `mpi_ranks: 1`. Pass the returned job ID and project path to
`get_run_status`. Once completed, inspect the run with `inspect_project`
and pass the same job ID and path to `get_result_summary`.

## Read the result

| Quantity | Observed |
|---|---:|
| Largest absolute displacement component | 0.0004274239717 m |
| Applied vertical force, unit depth | −200,000 N |
| Vertical support reaction, unit depth | +200,000 N |
| Status / trust level | completed / computed |
| Verification | null |

A separate CLI run of the same template returned the same displacement.
Both paths use the same solver. The vertical forces balance, but there is
no recorded independent verification here.

**Did you get 0.383 mm instead?** [Exercise 1](https://lab.haoming-luo.com/gallery/beam-en.html)
uses a different beam: 200 mm long, plane stress, with a probe at the free-end
midpoint. The CLI template uses a 1 m plane-strain beam and reports a maximum
over displacement components. Check the case and quantity before comparing.

## If the client reports success but there is no result

As a negative control, calling `inspect_project` on a nonexistent folder
inside the approved root returned `AFM-MCP-PATH-404` without creating the
folder. With adapter 0.1.0 the structured error was present even though
the SDK reported `is_error=False`. Check both the protocol flag and the
structured payload. The [development branch](../README.md#focused-discovery-unreleased)
documents different error handling.

If `describe_system` times out but `agentfem doctor` works in a terminal,
check that the client launches the same CLI and inherits any MPI settings
required by that installation. In this check, forwarding the terminal's
existing `FI_PROVIDER` setting to the adapter process resolved a timeout.
Do not copy the full shell environment or assume one provider suits all hosts.
