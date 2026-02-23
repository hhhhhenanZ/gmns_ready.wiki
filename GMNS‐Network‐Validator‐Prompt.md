<html>
<body>
<!--StartFragment--><html><head></head><body><h1>GMNS Network Validation Prompt</h1>
<p><strong>General Modeling Network Specification</strong>
<strong>Validation Rules &amp; Auto-Fix Specification</strong></p>
<p>Reference: https://github.com/asu-trans-ai-lab/TAPLite/wiki/Forward-Star-Network-Structure</p>
<hr>
<h2>GENERAL PRINCIPLES</h2>
<p>This document defines the validation rules for GMNS transportation network files. The following principles govern all validation behavior:</p>
<ol>
<li><strong>Report all issues.</strong> Classify each as Error (must fix), Warning (review), or Info (observation).</li>
<li><strong>Minimal modification.</strong> Only modify files when the fix is unambiguous and specified in the auto-fix rules.</li>
<li><strong>Never modify coordinates.</strong> x_coord and y_coord values are never changed. CRS issues are reported as errors only.</li>
<li><strong>Generate geometry from node coordinates</strong> when geometry column is missing. Use LINESTRING WKT built from the from_node and to_node coordinates. This produces straight-line geometry (acceptable for modeling; curved road shapes require the original extraction tool).</li>
<li><strong>Preserve original data.</strong> Do not drop columns, rename columns, or alter values unless explicitly required by a rule.</li>
<li><strong>Physical node zone_id must be empty/null.</strong> Any physical node with zone_id = 0 must be corrected to null (empty cell in CSV).</li>
<li><strong>Staged validation pipeline.</strong> Stage 1 (Levels 1–5) checks structural correctness, demand consistency, zone connectors, and graph reachability — "can a path exist?" Stage 2 (Level 6) checks path reasonableness from traffic assignment outputs — "is the path plausible?" If Stage 1 fails for an OD pair, Stage 2 is irrelevant for that pair. Do not run ODME (Level 7) or accessibility checks on structurally unreachable ODs.</li>
</ol>
<hr>
<h2>OUTPUT REQUIREMENTS</h2>
<p>Every validation run MUST produce the following outputs:</p>
<p><strong>1. validation_report.txt</strong></p>
<p>A plain-text report following the format specified in the Output Format section. This file is always generated, even if no errors are found.</p>
<p><strong>2. Corrected Files (only if modified)</strong></p>
<ul>
<li><strong>node_corrected.csv</strong> — generated if any node fix was applied (reindexing, zone_id cleanup, etc.)</li>
<li><strong>link_corrected.csv</strong> — generated if any link fix was applied (sorting, geometry generation, VDF fields, etc.)</li>
<li><strong>demand_corrected.csv</strong> — generated only if demand fixes were applied</li>
</ul>
<p>All corrected files must be provided as downloadable outputs to the user.</p>
<p><strong>3. Zone Connector Report (always generated)</strong></p>
<ul>
<li><strong>zone_connector_report.csv</strong> — always generated alongside the validation report. See Level 5 for column specification.</li>
</ul>
<p><strong>4. OD Failure Trace (if unreachable ODs detected)</strong></p>
<ul>
<li><strong>od_failure_trace.csv</strong> — generated only if unreachable ODs are detected. Shows sample failures with root-cause classification.</li>
</ul>
<hr>
<h2>LEVEL 1 — NODE FILE STRUCTURE &amp; FORWARD STAR</h2>
<p>The forward star representation requires zone centroids listed first, followed by physical nodes, with strictly increasing IDs throughout.</p>
<h3>1A — node.csv Required Fields</h3>

Field | Type | Description
-- | -- | --
node_id | int | Unique, positive, strictly increasing
zone_id | int / NULL | Zone nodes: zone_id = node_id; Physical nodes: must be NULL (empty cell), NOT 0
x_coord | float | Horizontal coordinate (longitude or easting)
y_coord | float | Vertical coordinate (latitude or northing)


<p><strong>Note:</strong> ODME cannot fix unreachable ODs; it can only reweight reachable flows to match observed counts. Ensure Stage 1 validation passes before running ODME. If inaccessible zones are detected in Levels 5–6, resolve those first — ODME will silently ignore unreachable OD pairs, producing misleading calibration results.</p>
<hr>
<h2>AUTO-FIX SUMMARY</h2>
<p><strong>Modify node.csv ONLY if:</strong></p>
<ul>
<li>ID structure invalid (not unique / not positive / not increasing)</li>
<li>Zone block not contiguous</li>
<li>Reindexing required</li>
<li><strong>Physical nodes have zone_id = 0 (must be corrected to NULL/empty)</strong></li>
</ul>
<p><em>NEVER modify x_coord or y_coord.</em></p>
<p><strong>Modify link.csv ONLY if:</strong></p>
<ul>
<li><strong>geometry column missing → auto-generate LINESTRING WKT from node coordinates</strong></li>
<li>Length invalid (≤ 0) and CRS is consistent for recomputation</li>
<li>Required computable fields missing (vdf_* fields, vdf_alpha, vdf_beta)</li>
<li>Incorrect speed rounding</li>
<li>Incorrect attribute formatting</li>
<li>Unsorted</li>
</ul>
<p><em>NEVER generate link_type — report as error.</em></p>
<p><strong>Modify demand.csv ONLY if:</strong></p>
<ul>
<li>Invalid zone IDs</li>
<li>Negative volumes</li>
<li>Missing required columns</li>
</ul>
<p><strong>NEVER modify accessibility output files.</strong> These are read-only inputs for diagnostic analysis. Report findings but do not alter origin_accessibility.csv, destination_accessibility.csv, inaccessible_od.csv, or google_maps_od_distance.csv.</p>
<hr>
<h2>OUTPUT FORMAT</h2>
<p>The validation_report.txt file must follow this exact structure:</p>
<pre><code>========================================
GMNS NETWORK VALIDATION REPORT
========================================

LEVEL [X] --- [LEVEL NAME]
------------------------------------------
Passed:
  - [check description]
Errors:
  - [FILE] Row [N]: [FIELD] --- [ISSUE]
Warnings:
  - [FILE]: [FIELD] --- [ISSUE]

Stats:
  [N nodes (Z zones, P physical), L links, C connectors]

Zone Connectivity Summary:
  - Connected components: [N] (largest contains [X]% of zones)
  - Zones with no outbound connectors: [list]
  - Zones with no inbound connectors: [list]
  - Isolated zones (not in largest component): [list]

Accessibility Summary (if Stage 2 files provided):
  - Fully inaccessible zones: [N] ([X]%)
  - OD pairs affected: [N] ([X]%)
  - Missing accessibility files: [list any not provided]
  - Distance ratio warnings (&gt;2.0): [N] pairs
  - Distance ratio errors (&gt;3.0): [N] pairs

Corrected Files:
  - link_corrected.csv
  - node_corrected.csv (only if reindexed)
  - demand_corrected.csv (only if fixed)
  - zone_connector_report.csv
  - od_failure_trace.csv (only if failures detected)

Change Summary:
  - [description of each change]

Errors Requiring Manual Action:
  - [description + remediation guidance]
</code></pre></body></html><!--EndFragment-->
</body>
</html>
