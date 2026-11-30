# WebMCP on Faraday

Devpost asks for repos that call `document.modelContext.registerTool`. Faraday does that through `@thegreataxios/webmcp-react` (installed from npm); the call site in the runtime is:

```js
document.modelContext.registerTool(descriptor, { signal, exposedTo })
```

(`@thegreataxios/webmcp-react` → `packages/react/src/provider.tsx`)

## Tools registered on the page

| Name | Purpose |
|------|---------|
| `describe_study` | Grid, spacing, intensity range, suggested window |
| `find_regions` | Connected components + drawing overlay |
| `focus_region` | Move crosshair to a found region |
| `set_view` | axial / coronal / sagittal / multiplanar / render |
| `export_findings` | Measurements JSON — **HITL confirm required** |

Journeys: `review` (orient + locate) and `report` (export). Both are active in the reading room.

Opening a NIfTI **replaces** the current study (one volume per tab). A load epoch drops stale tool results; mutating tools run through a one-at-a-time queue so concurrent agents don’t interleave on the shared viewer.

## Equivalent imperative shape

What judges see conceptually:

```js
document.modelContext.registerTool({
  name: "find_regions",
  description: "Find connected 3D regions by intensity window; return measurements only",
  inputSchema: {
    type: "object",
    properties: {
      min_intensity: { type: "number" },
      max_intensity: { type: "number" },
      min_volume_ml: { type: "number" },
      limit: { type: "integer" },
    },
    required: ["min_intensity", "max_intensity"],
  },
  execute: async (input) => {
    /* flood-fill in-tab; return mL / mm — never voxels */
  },
});
```

React wiring lives in `src/tools.tsx` via `<WebMCPTool />` and `<ExperimentalWebMCPGuardedTool />`.
