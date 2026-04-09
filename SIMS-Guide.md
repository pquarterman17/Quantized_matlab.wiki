# SIMS Depth Profiles

Import and visualize Secondary Ion Mass Spectrometry (SIMS) depth profile data.

## Import
```matlab
data = parser.importSIMS('sims_profile.csv');
```

The parser handles two CSV layouts:
1. **Paired columns:** Each element has its own depth + concentration column pair
2. **Shared depth:** First column is depth, remaining columns are element concentrations

## Output Structure
```matlab
data.time     % unified depth grid (nm)
data.values   % [N×M] concentration matrix (M elements)
data.labels   % element names (cell array)
data.units    % concentration units
```

### Grid Merging
When elements have different depth grids (paired layout), the parser interpolates all concentrations onto a common depth grid.

### Original Data Access
```matlab
origD = data.metadata.parserSpecific.originalDepths;         % cell array of original depth vectors
origC = data.metadata.parserSpecific.originalConcentrations;  % cell array of original concentration vectors
```

## GUI Usage
Load a SIMS CSV in BosonPlotter. The correction style auto-detects as "SIMS Depth Profile".

## Plotting
```matlab
data = parser.importSIMS('profile.csv');
plot(data.time, data.values);
xlabel('Depth (nm)'); ylabel('Concentration');
legend(data.labels);
```
