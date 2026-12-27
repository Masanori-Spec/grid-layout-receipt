# GridLayoutReceipt

[配布ZIPをダウンロード](./GridLayoutReceipt-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


Offline compatibility receipts for Java AWT GridLayout: rows-priority configuration, equal cells and integer remainder, left-to-right / right-to-left mirroring, visibility vs membership, preferred/minimum sizes versus actual cell bounds. A grid configured with two rows and two columns can display three columns when it has five components. Hiding a component is not removing it: the slot and the contribution to preferred/minimum size remain on the tested Java runtime. Equal layout dimensions alone do not preserve item ordering or positions.

Declare bounded synthetic fixtures, old and candidate operations, and specific observations to preserve. Search the minimum permitted edits and validate all considered histories against actual GridLayout and an independent integer allocation model. Useful for investigating migration of small desktop layout policies without launching an interface. No actual GUI display, real components, font, window, printer, real document, user data, network or arbitrary code. Unlike GridReserveBerth (Godot GridContainer missing-cell spacer synthesis) or GridPass (DBeaver stored-table-column layout), this is Java AWT fixed-grid state and geometry.

## Run

Python 3 standard library and trusted installed OpenJDK 21.0.13.1 source launcher (Linux / Python 3.12.16, java.desktop headless tested). No package installation required.

    python3 -B grid_layout.py plan examples/01-rows-override-cols.json --out receipt.json --export replay
    python3 -B grid_layout.py check examples/01-rows-override-cols.json receipt.json
    python3 -B replay/replay.py replay/recipe.json --out-dir observation

New paths only. Exit status 0 certified/checked, 3 HOLD, 2 invalid data or I/O. Export includes replay.py, GridLayoutProbe.java, recipe, trace, observations, .final and .evidence.json for each fixture. The .final file is canonical ASCII JSON with LF; it is not a screenshot. Check recomputes the full receipt.

## Concrete examples

- Two configured rows, two configured columns, five tiles. Effective layout 2×3: when rows are positive they determine the row count, and columns are computed from membership. Replacing with rows=0, cols=2 gives 3×2. Main example restores correct bounds and effective shape.
- For W×H=32×21, insets L,T,R,B=(1,2,3,4), gaps (3,2), and five tiles in 2×3, cells are 7×6. Free residual (1,1) is not distributed into bigger last cells; LTR first cell (1,2,7,6), RTL first (22,2,7,6). Odd extra horizontal pixel shifts to the other physical edge. RTL partial last row has occupancy [2,1,0,null,4,3] in physical row-major order.
- Hide large tile 4 in the five-member grid: preferred 82×48 and minimum 46×26 remain; actual bounds stay, yet the tile is marked invisible. Removing it yields 2×2 and changes preferred to 39×48, minimum 17×20, with later tile slots reflowing in general. The fixed headless component's visibility flag is not a rendered-pixel claim.
- Add an existing member: the harness calls Container.add(component) at the end; original membership identity is kept and its order may change. Removing an absent member is a no-op. Hidden detached members remain hidden on a later add.
- Tiny container 1×1, same insets and gaps: signed available track budget can produce -3×-3 bounds on the tested headless Java Component. A 10×8 container gives 0×0 cells. No clamp is assumed. These are measured geometry, not a recommendation to render negative bounds.
- Empty 2-row layout with zero insets and gaps (3,2) has preferred and minimum (-3,2) on the pinned JVM. For 0 rows/2 columns it is (3,-2). No components are laid out. A signed empty-track formula is observed, not a sensible UI minimum.
- Setting both axes to zero through constructor or a setter raises IllegalArgumentException; prior configuration and observed state retained. Expected exceptions are evidence rather than automatic HOLD.

## Contract version 1

1..8 steps, 1..4 fixtures with ASCII IDs, 1..60 views (at least one hard). Step old and 1..5 distinct choices; choice0 is the candidate. Fixture exactly shape, gap, size, insets, rtl, order, hidden.
- shape = [rows,cols], integers 0..4, not both zero.
- gap = [horizontal,vertical], integers 0..16; size=[W,H], 0..128.
- insets=[left,top,right,bottom], each 0..16. rtl boolean.
- order is a list of distinct component IDs from 0..7 (may be empty); hidden is bitmask 0..255 with bit i meaning component i is invisible whether attached or detached. Each component has fixed synthetic [preferredW,preferredH,minW,minH] preset:
  - 0 [10,8,4,3]; 1 [16,4,5,2]; 2 [5,20,2,6]; 3 [0,0,0,0]; 4 [24,18,12,9]; 5 [7,7,7,7]; 6 [2,30,1,10]; 7 [30,2,10,1].
- Host is an unrealized Container with custom fixed Insets. Tile is a minimal Component setting preferred/minimum dimensions explicitly. Every stage calls doLayout, then reads actual GridLayout preferredLayoutSize/minimumLayoutSize and actual bounds. No caching behavior of realized containers, dynamic layout callbacks, nested layouts, fonts, labels, special look-and-feel, repaint, focus, accessibility, events or graphics.

Each policy exactly op,a,b. Nonnegative bounded integers; validation:
- noop/reset a=b=0; reset restores fixture configuration and component state;
- grid(a,b): construct new GridLayout retaining prior gaps, both 0..4 including intentional invalid 0,0. rows(a) or cols(a): call respective setter, a 0..4 and b=0 (may produce zero/zero exception);
- gap(a,b): change hgap and vgap, 0..16; size(a,b): change W,H, 0..128;
- insets(a): b=0; fixed presets index0..9 [L,T,R,B]: [0,0,0,0], [1,2,3,4], [4,3,2,1], [2,2,2,2], [0,5,7,1], [7,1,0,5], [16,16,16,16], [1,0,0,1], [0,1,1,0], [3,7,1,5].
- dir(a): 0 LTR, 1 RTL, b=0.
- add/remove/hide/show(a): fixed component ID0..7; b=0. add at end, re-add moves existing to end; hide/show also change detached component visibility if not present. No arbitrary indexes or app objects.

## Coordinate model

With n members, positive configured rows r give effective [r,ceil(n/r)], else positive columns c give [ceil(n/c),c]. Visibility does not affect membership. Nominal preferred/minimum estimates use maximum declared component dimension on each axis across members, multiplied by corresponding effective track count, plus gaps and insets. Empty track count yields a signed negative one-gap term in the measured Java behavior. 

For nonempty layout, horizontal free budget = W - L - R - (c-1)*hgap. Cell width = budget/c truncated toward zero. Residue = budget - c*cellWidth. Half residue also truncated toward zero. LTR starts at L+half, advances by cellWidth+hgap. RTL starts with first cell right edge at W-R-half, steps left. Vertical allocation analogous top-down. No clamp for negative signed budgets in this bounded pinned execution, no floating-point rounding. The independent oracle counts tracks by repeated capacity, splits signed budget via repeated allocation and walks from leading physical edge, reconstructs occupancy and preferred/minimum by explicit track sums. Empty stage skips placed bounds, not preferred/minimum probes. Layout model makes no predictions for other LayoutManagers or arbitrary AWT component subclasses.

## Observations

Raw: shape (configured rows/cols), gap, size_px, insets, rtl, order, visible_flags (eight flags), bounds (eight [x,y,w,h] by ID or null if absent), preferred, minimum, result (void or exception), ready/status. Layout actual at each stage.

Derived:
- effective_shape, slot_of (per ID [row,logicalColumn,physicalColumn] or null), occupancy (physical row-major array incl null), empty_slots, ignored_cols (positive configured rows and configured column count different from actual, even if configured 0), hidden_members/visible_members in logical membership order, visible_bounds (null for hidden/absent);
- cell_size, track_remainder, leading_margins and trailing_margins (extra signed padding at physical left/top and right/bottom respectively, excluding insets; null if empty). Even for RTL these names denote physical edges. 
- negative_extent_count, zero_extent_count, outside_content_count (negative extents or not geometrically contained within inset content box), below_preferred_count, below_minimum_count across all members, preferred_fits_container and minimum_fits_container (dimension comparison only, even signed estimates), max_preferred_member/max_minimum_member (max dimension pair);
- moved_retained_ids (remaining members with changed bounds), removed_ids/added_ids, membership_changed (order or identity), visibility_changed, bounds_changed, retained_after_error, size (evidence byte count), output_hex, diagnostic/mismatch. Changed-state observations null at initialization; no hidden native side-effect claims.

View exactly id/fixture/stage (0 initial)/metric (state/status or any named above)/target old/candidate hard exact, soft secondary. Objective: number of edited choices from choice0, then count of changed declared views including soft, then lexicographic choice indices. Must complete entire earliest feasible edit depth; cap up to 10,000. Infeasible candidate set, unsupported runtime, unknown native/model discrepancy or cap before depth complete -> HOLD; no replay export. Errors and negative geometry are explicit evidence and not automatically disallowed; choose the observations appropriate to your scenario. No general automatic UI repair, visible-image accuracy or usability claim.

## Verify

    python3 -B tests/oracle.py
    for i in 0 1 2 3; do python3 -B tests/matrix.py --shard "$i" > "matrix-$i.json"; done
    python3 -B tests/matrix_merge.py .
    python3 -B tests/release.py
    sha256sum -c SHA256SUMS

75 synthetic examples, independent exhaustive choice oracle, broad deterministic geometry matrix, CLI / standalone replay, fresh output, invalid input, cap and mismatch HOLD. See VALIDATION.md. MIT (inherited source notices retained), JDK not bundled.

Primary references: [Java SE 21 GridLayout](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/GridLayout.html), [Container](https://docs.oracle.com/en/java/javase/21/docs/api/java.desktop/java/awt/Container.html), [GridLayout tutorial](https://docs.oracle.com/javase/tutorial/uiswing/layout/grid.html). The public API specifies row priority, uniform cells, and max-member desired dimensions with gaps/insets. The precise signed/odd remainder placement, hidden-member sizing and negative dimensions in unrealized components are measured pinned behavior; do not assume any different layout engine is covered.
