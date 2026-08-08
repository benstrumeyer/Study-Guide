D3. Everything, in order.

This is every file in this folder joined into one continuous read, in the order to walk through it. Nothing has been removed except code blocks, tables and diagrams, which do not read aloud. The original files are unchanged. Source links are below; the spoken text starts after them.

Source files in order:

1. [Index](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/_index.md)
2. [Rubric](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/rubric.md)
3. [Concepts](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/concepts.md)
4. [High Level Lesson](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/high-level-lesson.md)
5. [What D3 Is And The Dom It Touches](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L01-what-d3-is-and-the-dom-it-touches.md)
6. [Selections And Setting Attributes](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L02-selections-and-setting-attributes.md)
7. [The Data Join Enter Update Exit](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L03-the-data-join-enter-update-exit.md)
8. [Scales Mapping Data To Pixels](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L04-scales-mapping-data-to-pixels.md)
9. [Axes Gridlines And Ticks](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L05-axes-gridlines-and-ticks.md)
10. [Shapes And Generators Line Area Arc](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L06-shapes-and-generators-line-area-arc.md)
11. [Transitions And Animated State](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L07-transitions-and-animated-state.md)
12. [Interaction Events Tooltips And Brushing](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L08-interaction-events-tooltips-and-brushing.md)
13. [Layouts Force Hierarchy Stack And Canvas](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L09-layouts-force-hierarchy-stack-and-canvas.md)
14. [Responsive Reusable Chart Components](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/lessons/L10-responsive-reusable-chart-components.md)
15. [Debug](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/debug.md)
16. [Tools](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/tools.md)
17. [Dictionary](https://github.com/benstrumeyer/Study-Guide/blob/main/d3/dictionary.md)


Part 1. Index.

D3.js, Data Driven Documents.
From "I copied a bar chart" to "I build custom, reusable data visualizations from the primitives."

Map.
Rubric (rate yourself 1 10)
Concepts ladder (the route up)
Dictionary (every term)

Lessons.
L01: what d3 is and the dom it touches
L02: selections and setting attributes
L03: the data join enter update exit
L04: scales mapping data to pixels
L05: axes gridlines and ticks
L06: shapes and generators line area arc
L07: transitions and animated state
L08: interaction events tooltips and brushing
L09: layouts force hierarchy stack and canvas
L10: responsive reusable chart components


Part 2. Rubric.

D3.js, Data Driven Documents: 1, 10 Self Assessment Rubric.

D3 rewards honest self assessment more than most libraries because its power comes from composing many small primitives, selections, scales, shapes, layouts, rather than calling a single chart function. A shaky mental model at level 3 silently corrupts everything above it. Use this rubric to find where your understanding actually lives, not where you wish it did.
Accuracy note: This rubric is written from established knowledge. API names, method signatures, and module names are accurate as of recent D3 v7 releases, but D3's modular API evolves. Always verify against the official D3 documentation before relying on specific method signatures or package names in production.


Part 3. Concepts.

D3.js, Data Driven Documents: CONCEPTS Ladder.

D3 is not a charting library, it is a low level toolkit for binding data to the DOM and transforming it into any visual form you can express in SVG, HTML, or Canvas. Every abstraction you have seen in Highcharts or Chart.js is something you assemble yourself in D3, which makes it steep but permanent: the mental models transfer to any rendering target and any data shape. This ladder walks you from raw DOM mechanics up to production grade, accessible, reusable chart components.

Rung 1 Beginner What D3 Actually Is (and the DOM It Touches).

Cluster: D3 as a low level toolkit, not a charting library; the modular packages (, etc.); SVG and HTML as the rendering targets; loading D3 via ES module imports or a tag; the SVG coordinate system where is the top left corner and the y axis grows downward.

Handle: Hand build a single SVG bar as a with hardcoded x, y, width, height, and fill attributes, no D3 helpers, and explain in your own words why y is measured from the top rather than the bottom. Then append that exact same rect using so you see concretely which part of the browser's DOM API D3 is wrapping and which part it is leaving to you.

Rung 2 Beginner Selections: Grabbing Nodes and Setting Attributes.

Cluster: select versus selectAll; method chaining as D3's primary idiom, and; the practical difference between HTML attributes and CSS styles (and when each wins); selecting elements by tag name, class, and id; appending and removing elements from the DOM.

Handle: Select an existing empty SVG, append a group, then append three hardcoded circles inside it and set each circle's r, fill, cx, and cy through a chain of and calls, proving you can drive the DOM entirely from selections before any real data is involved.

Rung 3 Novice The Data Join: enter / update / exit.

Cluster: Binding data with; the three virtual selections, enter (new data, no element), update (data and element matched), and exit (element with no data); key functions for object constancy across updates; the modern convenience method versus the classic pattern; D3's declarative mental model of "describe what should exist" rather than "imperatively add elements."

Handle: Render a bar chart from a small array, then call the same render function twice more with a changed array, items added and items removed, and watch create new bars on enter, reposition survivors on update, and remove departed bars on exit. Use a key function so each bar is tracked by its datum's identifier, not its index, and confirm that a bar in the middle of the array survives correctly.

Rung 4 Novice Scales: Mapping Data to Pixels.

Cluster: Domain (data space) versus range (pixel space); scaleLinear, scaleTime, scaleLog, and scaleSqrt; scaleBand and scalePoint for categorical axes; sequential and ordinal color scales; to round domain edges; to prevent out of range output; to map pixels back to data values; paddingInner and paddingOuter on band scales; the margin convention  for carving out a plotting area inside the SVG.

Handle: Take the hardcoded coordinates from rung 3's bar chart and replace every number with a call to a scaleBand (categories on x) and a scaleLinear (values on y), applying the margin convention so there is room around the chart for future labels and axes. Confirm that adding or removing data items rescales automatically.

Rung 5 Intermediate Axes, Gridlines, and Ticks.

Cluster: The four axis generators, axisBottom, axisLeft, axisTop, axisRight; calling a generator on a selection via; controlling tick count, explicit tick values, and tick formatting via and; styling the domain path and tick lines with CSS; building subtle gridlines by passing a negative tick size equal to the chart height or width; rotating and truncating labels when categories are long.

Handle: Attach a formatted left axis (values with a unit suffix) and a bottom axis (category labels) to the rung 4 bar chart by appending a positioned for each and calling the generator on it. Then derive gridlines from the same linear scale by extending tick size inward across the plot, and style them to be visually subordinate to the data. Verify current tick formatting tokens in the d3 format docs before writing the format string.

Rung 6 Intermediate Shape Generators: Line, Area, Arc, and Pie.

Cluster: d3.line and d3.area with x and y accessor functions that produce an SVG d path string; curve interpolators (curveLinear, curveBasis, curveCatmullRom, curveStep) and their visual tradeoffs; for handling missing data points as gaps; d3.arc for drawing wedge shapes and d3.pie for computing start/end angles from raw values; d3.stack for stacked bar and area series; d3.symbol for scatter plot marks.

Handle: Build a line plus area chart over a time scale using accessor functions and curveCatmullRom, adding a check so null values render as visible gaps. Then build a donut chart by piping an array through d3.pie and feeding each datum to d3.arc, demonstrating that the same accessor generator pattern works radially as well as Cartesian.

Rung 7 Advanced Transitions: Animating Between States.

Cluster: with duration, delay, and ease; built in easing functions and how to choose them for data vs. decorative motion; interpolating numeric attributes, style strings, and SVG d path strings; chaining transitions sequentially and staggering them with delay as a function of index; the end event for post transition actions; interrupting in flight transitions; custom tweening with for non interpolatable values; animating the enter, update, and exit selections independently; checking and providing a fallback for users who have disabled animation.

Handle: Animate the rung 3 data join so entering bars grow up from the baseline, updating bars ease to their new height and position, and exiting bars shrink down and fade to zero opacity, all with a staggered index based delay so bars animate left to right. Gate the entire animation behind a check and snap to final state when the preference is set.

Rung 8 Advanced Interaction: Events, Tooltips, Zoom, and Brushing.

Cluster: Attaching and reading both the native DOM event and the bound datum from the handler arguments; pointer position with; building a hover tooltip div and a bisector based crosshair that snaps to the nearest datum on a continuous scale; for rectangular or one dimensional range selection and how to emit the selected domain to a linked view; for pan and semantic zoom (scaling the data domain rather than just the pixels); coordinating multiple charts through shared state; pointer events hit targets (transparent overlapping rects) to improve hover accuracy on thin marks.

Handle: Add a moving vertical crosshair and a floating tooltip to the rung 6 line chart, using d3.bisector to find the nearest datum to the pointer's x position. Then overlay a d3.brushX on the chart so dragging a region logs the brushed domain to the console, setting up the handoff point where you would filter a second linked chart in a real dashboard.

Rung 9 Expert Layouts and the SVG / Canvas Decision.

Cluster: simulation: nodes, links, forceManyBody (charge), forceCenter, forceCollide, forceLink, and the tick event loop; layouts, tree, cluster, partition, treemap, and pack, and the / walk; stack offsets and orders for streamgraphs; when the per node DOM cost of SVG becomes a bottleneck and a Canvas redraw loop is the right answer; hit testing on Canvas using a quadtree or an off screen color keyed canvas; hybrid architecture (SVG axes, Canvas marks) for the best of both worlds; for spatial lookups at scale.

Handle: Build a draggable force directed graph that updates node positions on each simulation tick, then re render the same node set on a element using a to find the hovered node on mousemove. Write a brief note on the rough element count at which you would switch from SVG to Canvas, and verify current community guidance against the D3 docs or Observable notebooks rather than relying solely on memory.

Rung 10 Master Responsive, Reusable Chart Components.

Cluster: The reusable chart closure pattern (a function that exposes chainable getter/setter accessors mirroring D3's own API style); responsive sizing strategies, viewBox plus CSS versus a ResizeObserver driven re render that recomputes scales on every resize; separating the data join render function from component configuration so the chart is idempotent; accessibility: ARIA on the SVG, and elements, focusable data marks with keyboard navigation, sufficient color contrast and a colorblind safe palette; integrating a D3 chart inside React or Svelte by choosing who owns the DOM (D3 owns the subtree via a ref, or React renders static SVG with D3 used only for math); testing scale behavior and snapshot testing output SVG; packaging the component for reuse across a codebase.

Handle: Refactor the running chart into a configurable closure component that exposes chainable accessors, and re renders idempotently when called repeatedly on the same container. Hook it to a ResizeObserver so it reflows on window resize. Add an ARIA and make individual marks focusable with visible focus styles. Then drop the same component function into a minimal React component via useEffect and a ref, documenting the DOM ownership contract as if publishing the chart for a team.


Part 4. High Level Lesson.

D3.js, Data Driven Documents: The Full Ladder.

D3 is not a charting library. It is a low level toolkit for binding data to the DOM (or a Canvas surface) and transforming it into any visual form you can express in SVG, HTML, or Canvas pixels. Every abstraction you've seen in Highcharts, Chart.js, or Recharts, bars, axes, tooltips, animated transitions, is something you assemble yourself in D3, from small composable primitives: selections, scales, shape generators, layouts. That makes D3 steep to learn but permanent to know: the mental models transfer to any rendering target and any data shape you'll ever meet.

By the end of Level 10 you will be able to: hand build any SVG/Canvas chart from raw data, keep the DOM in sync with changing data via the enter/update/exit join, translate data values into pixels with the right scale for the job, label your chart with real axes and gridlines, draw curves/wedges/stacks with shape generators, animate state changes smoothly and accessibly, make a chart interactive with tooltips/brushing/zooming, scale up to thousands of elements with force/hierarchy layouts and Canvas, and finally package the whole thing as a responsive, accessible, reusable component that drops into React, Svelte, or a plain script.

The ten levels build strictly on each other. Selections (L2) are the vocabulary the data join (L3) uses. The data join is what scales (L4) feed pixel values into. Scales are what axes (L5) render as human readable ticks. Axes sit around shapes (L6), which shapes then get animated by transitions (L7), which respond to interaction (L8), which must sometimes move to Canvas at scale via layouts (L9), all of which finally gets bundled into a reusable component (L10). Skipping a rung means the next one won't make sense.

How to use this lesson.

Read top to bottom once, in order, each level assumes fluency in everything before it. Treat the "Prove it" line at the end of each level as a real assignment: typing out a small working example cements the pattern far better than reading about it. Ask me (via voice) to re explain any concept, drill you with a quiz, or walk through the code for any level in more depth, I have the full source material to draw on.

The 10 Level Map.

Level 1 What D3 Actually Is (and the DOM It Touches).

Capability: You understand D3 as a modular, low level DOM manipulation toolkit, not a charting library that spits out a chart from a config object. You can draw a static SVG element by setting coordinates manually and explain why SVG's origin sits at the top left with y growing downward.

Cluster: D3 as a low level toolkit, not a charting library; the modular packages (, etc.); SVG and HTML as rendering targets; loading D3 via ES module imports or a tag; the SVG coordinate system.

Teaching.

Most charting libraries are like a graphic designer with total creative control: you hand over a config object, they hand back a finished chart, and you can't change a pixel without going back to them. D3 is the opposite, a master carpenter who builds exactly what you specify, with your data as the wood and the browser's live DOM tree as the workshop. It doesn't decide what a bar chart looks like; it gives you primitives (selections, scales, shapes) to make any visual encoding you can describe. The cost is that you own more decisions, which is why the underlying substrate, the DOM, SVG, and its coordinate system, is not optional background, it's the foundation everything else stands on.

The DOM is the browser's live in memory tree of every element on the page. Every, is a real JavaScript object; changing an attribute repaints immediately, no reload, no diffing framework layer. SVG is an XML vocabulary the DOM understands natively, which is why D3 defaults to it: unlike (a raster bitmap the browser draws and forgets), every SVG shape stays in the tree, individually inspectable, styleable, and addressable with event listeners. The core elements: (the canvas, with width/height), (x,y,width,height,fill), (cx,cy,r), (x1,y1,x2,y2), (a d attribute, a mini language of move/line/curve commands), and, a grouping element with no visual output of its own but a transform attribute that shifts every child at once (you'll use constantly, especially for axes and the margin convention).

The single most important beginner trap is the coordinate system: in SVG, is the top left corner, x grows right, and y grows downward, the opposite of math class coordinates. This is inherited from text layout, which starts top left and flows down. Practical consequence: a bar representing value 200 in a 300px tall chart does not start at. It starts at  and extends down to the bottom. This arithmetic, flip the range, or compute y as a subtraction, recurs in every chart you'll ever draw in SVG. Scales (Level 4) automate it, but only once you understand why you're doing.

D3 is not a monolith, it's a collection of focused packages you can mix and match: (select/append/attr), (scaleLinear, scaleBand, etc.), (tick/label generators), (line, area, arc, pie), (CSV/JSON loaders), (min/max/extent/sum/group). You can for everything, or import only the pieces you need for a smaller bundle, this modularity is a philosophy, not an accident: use what fits, ignore the rest.

Loading D3 has two paths. Script tag / CDN with and (fast to start; note that import requires, a classic tag cannot use ESM import syntax). Or + a bundler (Vite/Webpack/Rollup) for tree shaking in real projects.

takes a CSS selector or DOM node and returns a Selection, a wrapper object, not the raw element, exposing chainable methods. calls element.setAttribute under the hood on every node in the selection and returns the same selection so you can chain. is different: it creates a child and returns a new selection wrapping that child, so everything chained after targets the child, not the parent.

Pitfalls.

SVG elements require the namespace, plain silently fails to render; D3's on an SVG parent handles this for you automatically, one of its first real conveniences. sets structural/SVG presentation attributes; sets inline CSS which has higher specificity and will win over a stylesheet class, for geometry (x,y,cx,r,transform) always use. Confusing y with "value" produces upside down growth, remember. After, the chain targets the new child; keep parent and child in separate variables if you need both. Always give your root explicit width/height, an SVG with none can render at a browser default size or collapse.

Prove it: Hand build a single SVG bar as a with hardcoded, no D3, and explain in your own words why y is measured from the top. Then append that exact rect via so you see concretely which part of the DOM API D3 is wrapping.

Level 2 Selections: Grabbing Nodes and Setting Attributes.

Capability: You use select/selectAll to grab nodes by tag/class/id, chain, fluently, and know when each applies. You append and remove elements and understand why chaining returns the selection, not a scalar.

Cluster: select vs selectAll; method chaining as D3's primary idiom; attribute vs. CSS style vs. DOM property; selecting by tag/class/id; appending and removing.

Teaching.

Think of a selection as a lighting board control: point it at a group of fixtures and turn one knob to affect all of them simultaneously, no loop, no re query. returns a selection of at most one node (the first match); returns all matches. Both accept CSS selector strings or actual DOM nodes. Selections can be scoped, call on an existing selection to search only its descendants, which is the pattern you'll use almost exclusively in real code.

Almost every method returns the same selection object, which is why chains read like a sentence. sets a structural attribute (as a setter, returns the selection for chaining; as a getter with one argument, returns a string and breaks the chain). sets an inline CSS property (visual presentation: color, opacity, stroke width). / set textContent/innerHTML, prefer unless you genuinely need markup, for XSS safety. toggles a CSS class without disturbing other classes. is for live DOM properties that don't map 1:1 to attributes, the canonical case is form inputs, where value as a property reflects current state but as an attribute reflects only the initial value.

creates a new child of each node in the selection and returns a new selection targeting the created children, this is the first point where the chain's target changes. detaches nodes from the DOM. is like append but lets you control paint order (SVG paints in document order, so z index is really just DOM order).

Two escape hatches worth knowing early: runs a callback once per node (receiving datum, index, group) when a chained expression isn't expressive enough; runs a function once against the whole selection, this is exactly the mechanism axis/brush/zoom generators use, covered fully in Level 5.

Pitfalls.

fill/stroke/opacity are SVG presentational attributes, settable via either or, but CSS specificity always beats presentational attributes, so if a stylesheet sets, loses while (inline) wins. Convention: for geometry/structure, (or CSS classes) for presentation you might theme. d3.select vs d3.selectAll is a silent, partial bug, selecting with select only touches the first matching element even if a hundred exist. re targets the chain to the child, assign parent and child to separate variables if you need both later. CSS geometry values (cx,r) are unitless SVG user units, but CSS layout properties passed via (width,) need explicit units like. Scripts running before the DOM is parsed silently produce empty selections with no error, place at the end of or use DOMContentLoaded. on a non text element (like ) has no visible effect, use a sibling for labels.

Prove it: Select an existing empty SVG, append a group, then append three hardcoded circles inside it and set each circle's r, fill, cx, cy through a chain of / calls, proving you can drive the DOM entirely from selections before any real data enters the picture.

Level 3 The Data Join: enter / update / exit.

Capability: You bind an array to a selection with and work confidently with enter (new data, no element), update (matched), and exit (old element, no data). You use key functions for object constancy, and you use as well as the classic pattern.

Cluster: Binding data with; the three virtual selections, enter, update, exit; key functions for object constancy; vs classic; D3's declarative model.

Teaching.

Picture a café chalkboard menu: each morning some items are gone (erase), some carried over (update the price), some are new (write them). You never erase the whole board and start over, that loses continuity for anyone watching. D3's data join is exactly this chalkboard algorithm: hand it your new data array, and it diffs against the DOM elements already there, returning three sub selections you handle once each, enter (data with no element yet), update (data matched to an existing element), exit (an element whose data disappeared).

Calling on a selection does two things: assigns each datum to a node (stored as node. data, readable in DevTools via $0. data ), and computes the join. The direct return value of is the update selection; call and on it to get the other two. Nothing visible happens yet, you've only computed a diff.

By default, D3 matches by array index, datum 0 to node 0, and so on. This is fast but fragile: if becomes (A removed, D added), index matching hands "B" to whichever node used to hold "A", the bar snaps to a new label instead of the correct bar sliding. The fix is a key function, the second argument to: it returns a string identity D3 uses as a dictionary to match old nodes to new data by identity, not position. This buys object constancy, the perceptual principle that a mark representing "Sales in March" stays the same DOM element across redraws, so it can smoothly move rather than vanish and reappear, letting the viewer's eye track what changed.

The enter selection holds virtual placeholder nodes; on it creates the real elements, and attributes set here are the initial state. The update selection's elements already exist, you just adjust attributes reflecting new data, no re append needed. The exit selection's elements should be d (or animated out first, covered in L7), D3 never auto removes; you must act.

The modern method wraps the whole pattern. In its simple one arg form  it appends on enter, removes on exit, and returns the merged enter+update selection so you write shared attribute logic once. When enter and exit need distinctly different behavior, use the three callback form. The classic pre pattern, still appears throughout older code and is worth reading fluently; combines two selections into one so shared attribute logic runs once.

Pitfalls.

Forgetting the key function causes wrong labels/positions whenever data reorders or changes length, always key by a stable identity (d.id, d.name), reserving index matching for genuinely anonymous data. Using a bare tag selector  in a complex SVG can accidentally match axis tick rects too, causing runaway duplicate appends on every redraw, scope with a class (rect.bar). Setting attributes on only enter (survivors never update) or only on update (new elements never initialize) is a common asymmetry bug, fixes it by applying shared logic to the merge. Mutating a data array in place (, in place ) can make D3 compare a mutated array against already mutated bound data and see no diff, treat arrays as immutable, always pass a fresh array. Re creating the container / every render breaks continuity, create it once, outside the render function, and call render repeatedly on it. Not handling exit at all leaves stale elements on screen forever. Two joins representing the same conceptual item (e.g. bar rects and their text labels) must use the same key function or they'll track different identities and drift apart.

Prove it: Render a bar chart from a small array, then call the same render function twice more with items added and removed. Use a key function so each bar is tracked by identity, not index, and confirm a middle of the array bar survives correctly across both redraws.

Level 4 Scales: Mapping Data to Pixels.

Capability: You map data values to visual values with scaleLinear, scaleTime, scaleLog, scaleSqrt (quantitative) and scaleBand, scalePoint, scaleOrdinal (categorical). You set domain/range, apply, handle band padding, and use the margin convention.

Cluster: Domain vs range; scaleLinear, scaleTime, scaleLog, scaleSqrt; scaleBand/scalePoint for categories; sequential/ordinal color scales; paddingInner/paddingOuter; the margin convention.

Teaching.

A scale is a cartographer's conversion rule promoted to a first class object: it takes a domain (the data space extent, e.g. "0 to 1000 units sold") and a range (the pixel space extent, e.g. "0 to 480px") and becomes a pure function, call it with a data value, get a pixel back. Once built, no arithmetic anywhere else in your code; when data changes, update the domain in one place and every bar/axis/gridline using that scale corrects itself.

scaleLinear is the workhorse: continuous numeric domain, straight line mapping, means. scaleTime is a linear scale whose domain holds JS Date objects, handling DST and leap years for you, use it for any timeline x axis. scaleLog log transforms before mapping, for data spanning orders of magnitude (city populations, earthquake magnitudes); the domain must never cross zero. scaleSqrt (power scale, exponent 0.5) is specifically for mapping a quantity to a circle's radius, because area grows as radius², naively mapping value becomes radius makes a 2x larger value look 4x bigger; sqrt scaling corrects that so area is proportional to data.

scaleBand maps discrete category strings to evenly spaced pixel bands, essential for bar chart x axes. It returns a band's left edge; gives the actual bar width after padding. scalePoint is like band but places a single point at each category's center with zero width, for dot plots and categorical line charts. scaleOrdinal maps discrete inputs to discrete outputs with no spatial concept, its most common job is category becomes color; if inputs outnumber outputs it cycles the range. scaleSequential/scaleDiverging map a continuous numeric domain to a color interpolator (e.g. d3.interpolateViridis), used for heatmaps and choropleths.

expands a continuous domain outward to round numbers (max 973 becomes 1000), call it after setting the domain, since it operates on whatever domain is currently set. prevents extrapolation beyond the range for out of domain inputs, useful when interaction (drag/zoom) might produce values outside your data's extent. reverse maps range back to domain, this is how interaction works (Level 8): given a mouse pixel, tells you the corresponding date/value. Only continuous scales have, band and ordinal scales don't, because their mapping isn't one to one in the same sense.

Band scales take inner padding (, gap between bands as a fraction of the step) and outer padding (, margin before the first/after the last band); sets both at once. The margin convention is the universal D3 boilerplate for leaving room for axes/labels: define, compute and height similarly, then translate an inner by so all your scales' ranges run to width/height in inner coordinates while the margin space stays free for axes.

Pitfalls.

Forgetting to flip the y range is the number 1 mistake, SVG y grows downward, so a y scale range must be (not ), making the bar height formula always positive. Starting a bar chart's y domain at anything other than zero visually lies about the data, since bar length encodes quantity, always for bars (line/scatter charts, which encode position not length, are fine starting at the data min). Passing string categories into scaleLinear coerces them to NaN/0/1, use scaleBand for categorical x. Skipping and hand computing bar width ignores padding and produces overlaps. Forgetting the margin translate makes axis ticks and the plot area misalign or clip off screen. Calling before operates on the default domain and does nothing, always domain first. scaleBand has no, reverse mapping a pixel to a category needs a manual lookup against band edges (properly covered in L8). Setting the SVG's outer dimensions to the inner plot dimensions clips anything drawn in the margin (axes). Using (which returns of the data) for a bar chart y domain is usually wrong, you want explicitly.

Prove it: Take Level 3's bar chart and replace every hardcoded coordinate with a scaleBand (categories on x) and scaleLinear (values on y), applying the margin convention. Confirm that adding or removing data items rescales automatically.

Level 5 Axes, Gridlines, and Ticks.

Capability: You generate axes with axisBottom/axisLeft/axisTop/axisRight, call them on a via, control tick count/values/format, style ticks and the domain path with CSS, and produce gridlines from the same scale.

Cluster: The four axis generators; tick count, explicit tick values, tick formatting via /; styling domain path and ticks; gridlines via negative tick size; rotating/truncating long labels.

Teaching.

An axis is the legend of space, it translates screen coordinates back into human readable data units, the way a ruler held alongside an object gives its measurement., axisLeft, axisTop, axisRight each return a function object (not a DOM node or string!) that differs only in orientation: bottom/top are horizontal with ticks pointing down/up; left/right are vertical with ticks pointing left/right. Critically, axes are called, not returned, executes the generator with the selection as this, and the generator mutates that group by appending/updating (the baseline), and one per tick containing a and. This structure is stable across D3 versions, so your CSS targeting survives upgrades. Re calling on the same stored selection (e.g. after data changes) updates ticks in place rather than duplicating, this is essential groundwork for transitions in L7.

Since scales map into pixel space starting at, you position axis groups with transform: a bottom axis needs to sit at the chart's bottom edge; a left axis, if already inside a margin translated, needs no extra offset.

Three configuration methods control the labels. is a suggestion, not a command, D3 asks the scale for "nice" round values near that count; if you need an exact count and exact values, use instead, which bypasses the scale's own tick algorithm entirely. sets the label string via any function, typically for numbers (e.g. becomes, becomes ) or for dates (e.g. becomes ); consult current / docs for the full mini language since it's extensive. sets tick line length in pixels; negative inner values point inward into the chart, this is the entire mechanism behind gridlines: a second axis generator on a second group, same scale, with and (no labels, since you already have the real axis). Because it reuses the same scale, gridlines regenerate correctly on every data/resize update automatically. suppresses the two end cap ticks, a common cosmetic choice.

The domain path  and tick styling are pure CSS: to hide the baseline, / to restyle. Because tick groups carry class, you can post process specific ticks after the call, e.g. bolding a zero line, without forking the generator.

Pitfalls.

Calling the axis generator directly as a function  technically works but breaks the chain and confuses collaborators, always go through. Forgetting the bottom axis's renders it at the top, overlapping data. Clipped labels mean insufficient margin, increase the margin, don't shrink the font (rule of thumb: 60, 70px left margin for dollar amounts, 50, 60px bottom for rotated dates). scaleBand doesn't implement, D3 silently ignores it and shows every category; for dense categorical axes use explicitly (e.g. every other label). The gridlines group leaves a visible stub domain path at x=0, suppress with. Overlapping long x labels need either rotation ( on the tick text plus ) or truncation via a custom. Re appending a brand new axis on every data update (instead of storing and re calling on the same group) produces duplicate axes, append once at setup, call again on the same stored selection for updates. is a hint, not an exact count, if you need the exact count with auto chosen values, ask the scale directly  and pass the result to.

Prove it: Attach a formatted left axis (values with a unit suffix) and bottom axis (category labels) to the Level 4 chart. Derive gridlines from the same linear scale via negative tick size, styled to be visually subordinate to the data. Verify current tick formatting tokens against the d3 format docs before finalizing the format string.

Level 6 Shape Generators: Line, Area, Arc, and Pie.

Capability: You build line charts with d3.line and area charts with d3.area using / accessors, understanding the generator produces a d path string. You choose curve interpolators knowingly, handle gaps with, and build pie/donut charts with d3.pie+d3.arc.

Cluster: d3.line/d3.area with accessor functions producing a d string; curve interpolators and their tradeoffs; for gaps; d3.arc for wedges, d3.pie for angle computation; d3.stack for stacked series; d3.symbol for scatter marks.

Teaching.

An SVG 's d attribute is a compact pen command language: (move/lift pen), (line to), (Bézier curve), Z (close). A shape generator is a factory built function that already knows how to turn rows of data into this string, so you never hand compute path commands. The mental model, like a pasta machine: configure once (accessors, curve), then feed data through repeatedly for consistent output. returns a configured function; calling iterates the array, invokes your accessors per datum, and returns the finished d string, ready for.

The curve interpolator, set via, controls how segments connect, this is an editorial decision, not just an aesthetic one. curveLinear draws straight segments, the most honest, no visual interpretation implied. curveBasis is a B spline that does not pass through the actual data points, treating them as control points, makes noisy data look clean but implies smoothness that may not exist; reserve for approximate/decorative contexts. curveCatmullRom passes exactly through every data point while looking smooth, best of both worlds for time series. curveMonotoneX preserves monotonicity, avoiding artificial overshoot between points, good for financial/physiological data. curveStep/curveStepAfter/curveStepBefore draw staircases, right for genuinely discrete state changes (stock open/close, thermostat readings).

is with a floor: configure, (baseline, often a constant like height) and (the data ceiling) to get a filled polygon between them.

Real data has holes, a sensor drops offline, a reading is missing. on both d3.line and d3.area tells the generator to lift its pen (emit a fresh M instead of an L) wherever the predicate returns false, producing a visible gap rather than a misleading line through a null value. Critically, set on both the line and area generators with the same predicate, otherwise the area fills right through the gap even while the line correctly breaks.

is the radial generator: configure innerRadius (0 for a solid pie wedge, 0 for a donut), outerRadius, startAngle, endAngle (radians, measured clockwise from 12 o'clock, D3's radial convention, different from standard math angles). You almost never compute angles by hand, that's 's job: it's a layout, not a renderer, it converts a flat array of numeric values into an array of arc descriptor objects, where gives you back your original datum. Feed each descriptor straight into a configured to get the wedge's d string. returns the midpoint of a wedge, perfect for label placement.

follows the identical configure then call pattern for stacked bar/area charts: given rows of data and a list of series keys, it returns per series baseline/top pairs you feed into per series, the exact accessor pattern repeated one layer up. generates markers (circle, cross, diamond, square, star, triangle) for scatter plot points, same configure/call idiom again.

Pitfalls.

Shape generators need the entire array in one call, not one element per node, so bind with (singular, binds one value to one element), never (which is for joining an array across multiple elements and does nothing useful here). Forgetting on the area while setting it on the line leaves a filled polygon dipping through missing values even though the line correctly gaps. Choosing curveBasis for data where exact values matter (financial data) visually misrepresents the underlying numbers, since B splines don't hit the actual points, prefer curveMonotoneX/curveCatmullRom when you need smooth and accurate. Inside a pie/arc context, d.label is undefined, you must reach through d.data.label since d3.pie wraps your original datum. innerRadius/outerRadius accept accessor functions just like /, useful for hover expand effects. Forgetting on the y scale leaves the top data point flush against the chart's edge with no breathing room. SVG paints in document order, draw the area path before the line path, or the area (painted second) will cover the line.

Prove it: Build a line plus area chart over a time scale using accessors and curveCatmullRom, with rendering nulls as visible gaps. Then build a donut chart by piping data through d3.pie into d3.arc, proving the same generator pattern works radially.

Level 7 Transitions: Animating Between States.

Capability: You animate with, setting duration/delay/ease, interpolate numeric attributes/styles/path strings, stagger by index, chain via, custom tween non interpolatable values, animate enter/update/exit distinctly, and respect.

Cluster: with duration/delay/ease; built in easing functions; interpolating attrs/styles/d strings; sequential and staggered transitions; event; interrupting in flight transitions; custom; independent enter/update/exit animation; reduced motion accessibility.

Teaching.

If bars just snap to new heights on a data refresh, the viewer has to do the cognitive work of comparing remembered state to current state, bar by bar. If bars slide smoothly, growth/shrink/movement transfers information directly through the animation itself, this is object permanence applied to graphics, and it's not decoration, it's information design. D3 transitions are first class citizens of the data join you already know: entering elements announce arrival, updating elements communicate change, exiting elements signal departure, all synchronized.

Calling on a selection creates a transition object, same nodes, different pipeline: instead of setting attributes immediately, / calls register tweens, functions called once per animation frame with a progress value. D3's scheduler (built on requestAnimationFrame) drives all active transitions from one shared loop, which is why this is efficient at scale, one rAF loop, not one timer per element.

Easing turns linear elapsed time into a possibly non linear progress curve, the default d3.easeCubicInOut is a gentle S curve mimicking real object physics (slow start, fast middle, slow finish). D3's interpolators  automatically handle numbers, colors (RGB by default, beware muddy mid transition grays when going blue becomes red; use d3.interpolateHcl explicitly for perceptually uniform color transitions), and SVG transforms. Path d strings interpolate via basic string interpolation, which only works correctly if both paths have the same number of commands, otherwise you need a custom tween or a library like flubber.

Every transition has a name (default: unnamed). A second transition with the same name on the same element interrupts the first, the element jumps to its current interpolated state and the new transition starts fresh from there. This is correct, intentional behavior, not a bug: it handles rapid interaction (a fast dragged slider) gracefully instead of queueing a backlog. Named transitions  only interrupt same named transitions, letting you run genuinely concurrent animations on different attributes of the same element.

duration and delay (both settable as constants or functions) are independent, a 100ms delay + 600ms duration finishes at 700ms. Staggering, makes elements animate in sequence left to right rather than all at once, directing the eye. The execution order to memorize: (1) binds and computes enter/update/exit synchronously; (2) /manual handling adds/removes DOM nodes synchronously; (3) registers tweens; (4) the rAF loop runs them asynchronously; (5) the event fires per element on completion.

The critical workflow discipline: set the enter selection's initial (pre animation) state synchronously, before calling, D3 interpolates from whatever the current attribute value is, and if never set it defaults ambiguously. Then merge enter+update and transition to final values together, sharing one object across all three join phases so exits/updates/enters stay synchronized (independently created transition objects can desync by milliseconds). Exit elements get their own, chained after a transition fires after it completes, not instantly.

fires once per element, not once for the whole selection, for "when everything's done," use the Promise based instead, which resolves once all elements finish, enabling clean await chains. Text content is not smoothly interpolatable, inside a transition snaps rather than animates; a counting effect needs a custom that writes formatted intermediate numbers each frame.

Accessibility is not optional: check and set duration to for those users, this still completes the transition (firing, honoring ) instantly rather than skipping the whole mechanism, which matters if downstream code depends on transition events.

Pitfalls.

Forgetting to set enter elements' initial state before transitioning causes bars to fly in from or grow from the wrong place, always set synchronously first, transition second. Calling on exit elements without a transition makes them vanish instantly while everything else animates smoothly, jarring; always. Skipping a key function on causes updates to jump to wrong positions whenever data reorders. Creating independent calls per sub selection (rather than one shared transition object) causes visible desync from floating point timing differences. Animating inside a transition just snaps at the start (or end) rather than counting, needs a custom tween. Ignoring interruption isn't itself a bug (D3 handles rapid re triggering correctly by default) but using different transition names for what should be the same sequential update accidentally prevents that correct interruption. Skipping the check is a real accessibility failure, not a nice to have, vestibular disorder users can experience genuine discomfort. Animating d path attributes across data changes with different point counts produces visually broken intermediate morphs, either keep point counts stable or use a shape aware library like flubber.

Prove it: Animate Level 3's data join so entering bars grow up from the baseline, updating bars ease to new height/position, and exiting bars shrink and fade, all staggered by index so bars animate left to right, gated behind a check that snaps to final state instantly when set.

Level 8 Interaction: Events, Tooltips, Zoom, and Brushing.

Capability: You attach handlers reading both event and datum, get pointer position with d3.pointer, build hover tooltips and a bisector based crosshair, use for range selection and for pan/semantic zoom, and expand hit targets on thin marks.

Cluster: reading event + datum; hover tooltip + bisector crosshair snapping to nearest datum; for rectangular/1D selection feeding a linked view; for pan and semantic zoom; coordinating multiple charts; pointer events hit targets.

Teaching.

Think of a flight tracker map: hover a route, a callout appears; drag select a region, a sidebar filters. D3 achieves this via three collaborating pieces: event listeners (, the handler signature is, where d is the datum bound to that node by the data join, retrieved automatically from node. data ); pointer position math ( converts raw viewport coordinates into your SVG's local coordinate space, correctly accounting for any transform, always prefer this over event.offsetX, which misbehaves across nested elements and browsers); and gesture recognizers (, reusable behaviors you attach to a group and receive back a selection/transform to apply elsewhere).

For elements not part of a data join (an invisible overlay rect drawn purely to catch mouse events), d is undefined and you locate position via scale inversion instead. A bisector  wraps binary search for finding the nearest datum in a sorted array in O(log n): invert the pointer's pixel x back to a domain value via, bisect to find the insertion index, then compare the neighbors at and i to pick whichever is actually closer. This is how a line chart crosshair snaps to the nearest real data point rather than interpolating between them.

A crucial, non obvious detail: you rarely attach mousemove directly to a line's, its hit region is only the visible stroke itself, so the tooltip flickers the instant the cursor drifts a pixel off the line. The fix is an invisible overlay covering the full plot area, with (needed because would otherwise make it transparent to events in some browsers), placed last so it sits on top and catches everything; your handler does the bisector math from there.

(/brushY/brush) installs drag select listeners on a, painting the familiar translucent selection rectangle and adding its own and handle rects automatically (styleable via CSS). It fires start/brush/end events whose event.selection gives in pixel coordinates, map these through xScale.invert to get real domain values (dates, numbers) ready to filter or re scale a second, linked chart. Always guard against (a plain click without drag).

works the same way, firing zoom events with event.transform, a object where k is the scale factor. The canonical semantic zoom pattern (data repositions/rescales rather than the whole SVG stretching) uses, which returns a new, non mutating copy of a scale reflecting the current zoom, redraw your axis and paths against this rescaled copy while the original scale (used elsewhere, e.g. by a brush) stays untouched.

A coordinated view is nothing more than two charts sharing a piece of state, a domain array, a selected ID set, updated by one chart's interaction and read by another's redraw function; no framework required for a simple case, just a shared variable and a redraw call. Getting the CSS right matters: on purely decorative elements (crosshair lines) so they don't intercept events meant for the overlay beneath; on the invisible overlay rect so doesn't make it inert.

Pitfalls.

Attaching mousemove directly to a makes the tooltip flicker off the moment the cursor leaves the narrow stroke, always use an invisible full area overlay rect instead. Using event.offsetX instead of d3.pointer breaks under scrolling, nested transforms, or embedded SVG. Once a brush exists on the same element, its own internal overlay rect can block your tooltip's mousemove, either place your catcher inside the brush group, or it after. A bisector query near the array's edges can index out of bounds, always guard both neighbors. Attaching both and to the same element makes one drag trigger both, use separate elements (a classic "focus + context" layout: brush on a small context chart, zoom on the larger focus chart) or explicit mode switching. Forgetting on crosshair/decorative elements makes them catch events meant for the overlay, causing flicker or premature mouseleave. Always guard at the top of a brush handler, a plain click without drag sets event.selection to null. only exists on continuous scales, band/ordinal scales need a manual lookup by comparing pixel position against band edges.

Prove it: Add a moving vertical crosshair and floating tooltip to Level 6's line chart, using d3.bisector to find the nearest datum to the pointer's x position. Overlay a d3.brushX so dragging a region logs the brushed domain to the console, the handoff point where a real dashboard would filter a second linked chart.

Level 9 Layouts and the SVG / Canvas Decision.

Capability: You configure a simulation with node/link forces, tick it to convergence, and render interactively. You traverse hierarchical data with d3.hierarchy into tree/cluster/partition/treemap/pack layouts. You recognize when SVG's per node DOM cost becomes a bottleneck and migrate marks to Canvas with quadtree based hit testing.

Cluster: (nodes, links, forceManyBody, forceCenter, forceCollide, forceLink, the tick loop); layouts (tree, cluster, partition, treemap, pack) and the descendants/links walk; stack offsets/orders for streamgraphs; the SVG vs Canvas performance decision; hit testing with a quadtree; hybrid SVG+Canvas architecture.

Teaching.

A layout is a city planner, not a construction crew: it computes where things should go (node.x, node.y, or for hierarchies ), then hands the numbers back to you to draw with the primitives you already know (select, attr, path generators). This separation means the same underlying data structure can feed a tree, a treemap, or a circle pack layout with a nearly one line swap, since your drawing code is already written.

Force simulation  is a physics engine running on your JS thread: it maintains node objects (and optionally links) and applies registered forces, functions that nudge velocities each tick. approximates n body repulsion/attraction (negative strength repels, positive attracts) using a Barnes Hut approximation via an internal quadtree, for O(n log n) instead of O(n²). pulls the whole graph's center of mass toward a point so it doesn't drift off screen. is a spring holding connected nodes near a target distance. prevents overlap. Each timestep is a tick; after each, the simulation fires a event you listen to and redraw positions from. Alpha is the simulation's "temperature" (0, 1), forces scale with it, and it decays toward alphaMin over roughly 300 ticks by default, cooling the layout to rest; you reheat it (e.g. during a user drag) with, and must reset on drag end or the simulation never cools. Pinning a node with d.fx/d.fy overrides the simulation's computed position, always null out both together when releasing, or the node stays pinned on one axis forever.

Hierarchy layouts  all start from, converting a nested parent children object into a node structure with, walked via /. Five layouts share this root: fills node.x/node.y for a tidy node link tree; is the same but aligns leaves at equal depth; fills (a sunburst if rendered in polar coordinates); similarly fills rects, tiled to be proportional to value; fills for nested circle packing. Crucially, you must call on the root before passing it to a size based layout (treemap, pack) or every node gets zero area.

(technically part of, conceptually an "algorithm" like the others) takes tabular rows and series keys and returns baseline/top pairs per series per row, fed into for stacked charts. Choosing stackOffsetWiggle + stackOrderInsideOut produces the classic streamgraph, minimizing visual wiggle, but this requires the input rows to already be sorted by the x key (e.g. time), or bands cross confusingly.

When to leave SVG. SVG is retained mode: every element participates in CSS cascade resolution, layout, hit testing (the browser walks the DOM tree on every mousemove), and paint/compositor tracking, overhead that's roughly constant per node. The community rule of thumb (subject to change as browsers evolve, verify current guidance): under 500 nodes, use SVG freely; 500, 2,000, profile before deciding; over 2,000 simultaneously animated nodes, move the marks layer to Canvas while keeping SVG for axes/labels/legends (low node count, high interactivity value). Canvas is immediate mode: you issue draw calls (, ), the browser retains only pixels, and no DOM overhead accumulates, but you lose free hit testing, CSS styling, and accessibility.

Canvas has no or, you need a spatial index for hit testing. indexes 2D points recursively into quadrants for O(log n) nearest point queries: build it with / accessors and, then returns the nearest node or undefined. Rebuild after each simulation tick if you need live hover during animation (costly at scale, consider rebuilding only every few ticks, or only once the simulation cools/ends). The cleanest large scale architecture is hybrid: Canvas for the heavy marks layer, an absolutely positioned SVG overlay  for axes/gridlines/annotations, combining Canvas's performance with SVG's crisp text and CSS theming.

Pitfalls.

Replacing a links array without also calling and leaves the simulation holding dangling object references. Forgetting to reset on drag end leaves the graph perpetually jiggling. Setting instead of (plus ) produces blurry rendering on HiDPI screens. Rebuilding the quadtree on every single tick can be too slow for very large n at 60 ticks/sec, rebuild less frequently, or only after cooling. with no second argument defaults to event.currentTarget, which misbehaves if the canvas is CSS scaled but not DPR scaled, pass the canvas element explicitly. Calling a size based hierarchy layout before produces zero area rectangles. with rows missing some keys produces NaN baselines, normalize every row to have every key. Forgetting to null out both fx and fy together leaves a node pinned on one axis. Reaching for SVG containers with thousands of children out of habit when you've already moved to Canvas adds nothing but DOM cost, at Canvas scale, all drawing goes through ctx, full stop. Streamgraph stackOrderInsideOut needs pre sorted input by the x key or bands visibly cross.

Prove it: Build a draggable force directed graph updating node positions on each tick, then re render the same node set on a using a to find the hovered node on mousemove. Write a brief note on the rough element count where you'd switch from SVG to Canvas, and verify current community guidance against the D3 docs or Observable notebooks rather than relying solely on memory.

Level 10 Responsive, Reusable Chart Components.

Capability: You write charts as reusable closures with chainable getter/setter accessors, choose between viewBox based and ResizeObserver driven responsiveness, keep render logic separate from configuration, build in accessibility, and integrate cleanly with React/Svelte by consciously choosing DOM ownership.

Cluster: The reusable chart closure pattern; responsive sizing (viewBox + CSS vs. ResizeObserver driven re render); separating render from configuration for idempotency; accessibility (ARIA roles, /, focusable marks, contrast); D3 in React/Svelte DOM ownership; testing/snapshotting; packaging for reuse.

Teaching.

A one off chart script is instructions for a specific moment; a component is a self contained object with a public API that can be configured, mounted, updated, and unmounted by code it's never met. The analogy: a guitar amplifier exposes knobs (gain, treble, volume) and one input jack, you never rewire it to get a different sound, and unplugging leaves no hum behind. D3's closure based reusable chart pattern (Mike Bostock's 2012 "Towards Reusable Charts") is exactly that amplifier.

The pattern: a factory function  closes over private configuration variables ("the knobs") and returns a callable chart function exposing chainable getter/setter accessors. Every accessor follows one contract: called with no argument, return the current value (getter); called with an argument, set it and return chart (setter), this is what makes chain. You invoke the chart via, which calls, which iterates with, giving render both the DOM node and its bound datum.

The key to idempotent rendering, calling the chart repeatedly on the same container without duplicating DOM, is applying the data join mental model (L3) to the structural scaffolding itself, not just the data marks. On first call there's no SVG, so enter creates exactly one; on every subsequent call, the same SVG is found by the update selection and its attributes refresh, nothing is ever created twice. Every structural piece (g.inner, the line ) follows this same triple.

Responsiveness has two strategies. viewBox scaling: set a fixed plus preserveAspectRatio and CSS, the browser scales the whole SVG like an, zero JS cost, but text and stroke widths scale too (can look too thin/thick at extreme sizes), and a D3 axis computes tick density based on the coordinate system width you declared, not the rendered CSS width, at small rendered sizes ticks can overlap unless you measure the actual rendered width and pass it to. ResizeObserver driven re render: observe the container, read contentRect.width on resize, call (mutates the closure, returns chart), and again, because render is idempotent, "calling again" is cheap, and you get full control (fixed text size, fixed stroke width, axes reformat to fit). Debounce to roughly one animation frame ( 16ms) to avoid redrawing 60 times/second during a smooth container resize.

Framework integration comes down to choosing who owns the DOM. Option A, the framework (React/Svelte) owns the DOM; D3 is used only as a pure math library (scales, tick arrays, path string generators) inside JSX/template markup. This is the approach libraries like Recharts and Nivo take; axes are the awkward part since d3.axisBottom mutates a node directly, so you either wrap axis rendering in a small component using a ref + effect, or hand compute tick positions as JSX. Option B, D3 owns the DOM fully inside a ref held container; the framework wraps lifecycle only ( in React; onMount + reactive statements in Svelte, which fits Option B especially naturally). Option B is best for dropping a mature, already working D3 chart into a framework without rewriting it; the framework's dependency array/reactive statement should mirror exactly what the closure's accessors expose.

Accessibility is a non negotiable layer, not a nice to have. Structural ARIA: plus appended (short accessible name) and (longer description) elements, both read by screen readers before SVG content, tells assistive tech to treat the whole SVG as one image rather than traversing children. Focusable marks: $ d.name: $ d.value on individual bars/points lets keyboard users Tab through data, and wiring the same handler to focus as to mouseover gets keyboard accessible tooltips nearly free. Never encode meaning with color alone (WCAG 2.1 SC 1.4.1), pair with shape, texture, or direct labels, and verify contrast ratios (at least 3:1 for large graphical objects) with a tool like WebAIM's checker. Always gate transitions (including enter time animations, easy to forget since they fire on first render too) behind the media query.

Packaging: document every accessor with a type, default, and one line description (a JSDoc block at minimum, an API table for a README); list D3 submodules as peerDependencies so consumers' tree shaking covers chart code too; a headless DOM test (jsdom/happy dom) asserting the right count of / elements with expected attributes turns the idempotent render into something genuinely unit testable.

Pitfalls.

Bare calls inside the render function (instead of the idempotent selectAll+data( null )+enter+merge triple) duplicate SVGs/groups/paths on every call, test by calling the chart twice on one container and checking for duplicates. Caching a DOM reference  in the outer factory scope (rather than inside render) breaks the moment the same factory is used on two containers, they'd share one variable and only the last container wins; all DOM references must be derived fresh inside render via the idempotent pattern. Forgetting to a mounted ResizeObserver on unmount leaks both the observer and the closed over dataset, always return a cleanup function. In React, an object/array dependency (the raw data array, a margin object) compared by reference triggers the effect on every parent re render if not memoized with useMemo, a very common accidental infinite repaint bug. viewBox scaling alone doesn't fix tick crowding at small rendered widths, still compute using the actual measured CSS width. Sharing one chart factory instance across two containers (instead of calling the factory twice, lineChart and lineChart again) means a later call retroactively changes both containers' next render. Forgetting specifically for enter time animations (paths growing from zero length, circles scaling in) is easy to miss even after handling it for updates.

Prove it: Refactor the running chart into a configurable closure exposing chainable accessors, that re renders idempotently when called repeatedly on the same container. Hook it to a ResizeObserver so it reflows on resize. Add an ARIA and make individual marks focusable with visible focus styles. Then drop the same component into a minimal React component via useEffect and a ref, documenting the DOM ownership contract as if publishing the chart for a team.

Glossary.

accessor function, A plain function extracting a value from a datum, passed to scales, shape generators, and other helpers so D3 knows what field to read. Separates data shape from rendering logic.

ambient transform, A CSS/SVG transform on a container shifting the coordinate origin for all children. The margin convention uses this to push the plot area inward.

arc generator, Produces d string for wedges/rings from innerRadius, outerRadius, startAngle, endAngle.

area generator, Draws a filled region between a baseline (y0) and top line (y1) accessor, plus optional curve.

ARIA, W3C standard for annotating elements with roles/labels/states for screen readers (, ).

attrTween: animates an attribute via a custom per frame factory instead of automatic interpolation.

axis generator, Function from; when ed on a selection, appends/updates the axis DOM.

band scale, Maps discrete categories to evenly spaced pixel bands.

bisector, Binary search wrapper with /, finding insertion index for nearest datum lookups.

brush (/brushX/brushY), Drag select behavior emitting start/brush/end events with pixel space event.selection.

Canvas, Imperative pixel based drawing surface; faster than SVG at scale, no retained DOM nodes, no built in hit testing.

charge force, n body repulsion (negative strength) or attraction (positive), Barnes Hut approximated via quadtree.

clip path, SVG masking children to a shape; used to prevent marks overflowing axes during pan/zoom.

collision force, Prevents simulation nodes from overlapping.

continuous scale, Any scale mapping a continuous domain to a continuous range (linear, log, power, time, sequential). Contrast ordinal/band.

coordinate system, SVG's origin is top left; y increases downward. Y scales are typically range flipped.

curve interpolator, Object (curveLinear, curveCatmullRom, curveStep, etc.) controlling how a line/area connects points.

d3 array, Statistical/array utilities: min, max, extent, sum, mean, median, group, rollup, bin.

d3 format, returns a number formatting function (printf inspired mini language: padding, precision, prefix, notation).

d3 interpolate, and typed variants; transitions use these under the hood.

d3 scale chromatic, Sequential/diverging/categorical color schemes (schemeTableau10, interpolateViridis).

d3 shape, Module housing line, area, arc, pie, stack, symbol, link generators, curves.

d3.pointer(event, container), Extracts pointer position relative to a container, replacing older d3.mouse/d3.touch.

data binding / data join, Associating a datum with a DOM node via; computes enter/update/exit sub selections.

defined accessor, on line/area generators; false inserts a gap instead of drawing through missing data.

delay; time before a transition starts; staggering via.

diverging scale, Continuous domain with a meaningful midpoint mapped to diverging output.

domain / range, A scale's input space / output space.

easing, Function remapping linear animation progress to a non linear curve (easeCubicInOut, easeElasticOut, easeLinear).

enter / update / exit selection, The three sub selections of a data join: new data w/o element, matched data+element, element w/o data.

general update pattern, The bind becomes enter becomes exit becomes update workflow; encapsulates it in one call.

gridline, Reference line at each tick position, produced via an axis generator with large negative tickSize and empty tickFormat.

hierarchy, Converts nested data into a node structure with depth/height/parent/children/value.

inner/outer radius, Arc generator's distance from center to inner/outer edge.

interpolation, Computing intermediate values as t sweeps 0 becomes 1; underlies all transitions.

join, High level method executing the full enter/update/exit cycle in one call.

key function, Second arg to; returns a string identity so D3 matches by identity, enabling object constancy.

linear scale, Continuous, proportional domain becomes range mapping.

line generator, Produces a d path string from / accessors and a curve.

link (shape), linkHorizontal/linkVertical: smooth Bézier curves connecting nodes in tree/network diagrams.

log scale, Logarithmic transform before mapping; domain must not cross zero.

margin convention, Standard pattern of reserving pixel margins, computing an inner plot area, and translating a by.

merge; combines two selections for shared subsequent operations.

node (force simulation), Object in the nodes array; simulation mutates x,y,vx,vy,fx,fy in place over ticks.

object constancy, The principle that a datum's visual mark stays the same DOM element across updates, enabling smooth tracked animation; requires a key function.

ordinal scale, Discrete input to discrete output lookup, most commonly for color.

pack layout, Hierarchy layout positioning circles proportional to value, nested inside parent circles.

path d attribute, The move/line/curve/arc command string defining an SVG 's shape.

pie generator, Converts values into arc descriptor objects (startAngle/endAngle/data) for feeding to.

point scale, Like band scale but positions a single point per category with zero bandwidth.

power scale (/scaleSqrt), Maps via; sqrt (k=0.5) keeps circle areas proportional to data.

prefers reduced motion, Media query signaling reduced animation preference; charts should zero transition durations accordingly.

quadtree, 2D spatial index for fast nearest neighbor/region queries; used internally by charge force and for Canvas hit testing.

range, A scale's output space (pixels, or a color/interpolator).

reusable chart pattern, Closure based chart with chainable getter/setter accessors (Bostock's convention).

ResizeObserver, Browser API firing on element size change; drives responsive re renders.

scale, Function mapping domain values to range values; the central data becomes pixel abstraction.

selection / selectAll, D3's core wrapper object around one/all matching DOM nodes, exposing chainable read/write methods.

sequential scale, Continuous numeric domain to continuous color output.

shape generator, Any function producing path data from arrays: line, area, arc, link, symbol, stack.

stack, Computes stacked baseline/top line pairs per series for stacked charts; configurable offset/order.

symbol, Generates markers (circle, cross, diamond, square, star, triangle, wye) for scatter plots.

threshold scale, Maps a continuous domain to discrete outputs via explicit breakpoints.

tick / tick format / tick loop, An axis's per value mark+label; the formatting function for its label; the internal step loop of a force simulation.

time scale, Linear scale over JS Date objects, handling calendar irregularities; scaleUtc is the UTC variant.

tooltip, Overlay (div or SVG group) near the cursor showing hovered datum detail.

transition, Creates an animated change to new attribute/style values over a duration and easing curve.

tree / treemap layout, assigns x/y for a node link diagram (cluster aligns leaves); recursively subdivides a rectangle by value.

tween, Custom per frame interpolation factory.

update selection, DOM elements matched to new data in a join; retain data binding, target for attribute/transition updates.

viewBox, SVG attribute defining coordinate system + aspect ratio independent of rendered pixel size; enables responsive scaling.

zoom / zoom transform, Pan/zoom behavior; the transform object (translation + scale factor), applied via rescaleX/rescaleY to keep axes readable.


Part 5. What D3 Is And The Dom It Touches.

What D3 Actually Is (and the DOM It Touches).
D3 is a DOM manipulation library, not a chart library: it gives you precise, composable tools to bind data to document elements and control every pixel, nothing is drawn for you automatically.

Tier: Beginner Lesson handle: Hand build a single SVG bar as a with hardcoded, no D3 helpers, and explain why y is measured from the top, then append that same rect using so you see the DOM API D3 wraps.

Intuition.

Imagine you hired a graphic designer and gave them total creative freedom to make you a bar chart. They hand you back a polished PDF and you cannot change a single color without going back to them. That is what most charting libraries feel like, Highcharts, Chart.js, Recharts. They own the output. You configure; they render.

Now imagine instead you hired a master carpenter and said: "Here is my living room. Here is my wood, my stain, my hardware. Build me exactly what I describe." The carpenter does not guess what kind of shelf you want. Every dimension, every joint, every finish is under your direction. The carpenter is fast and skilled, but they execute your specification, not theirs.

D3 is the carpenter. The "wood" is your data. The "living room" is the browser's Document Object Model, the live tree of HTML and SVG elements that the browser renders. D3's job is to help you manipulate that tree with surgical precision in response to data. It does not decide what a bar chart looks like. It gives you the primitives to make any visual encoding you can describe.

This distinction matters enormously in practice. When a charting library does not support what you need, say, a beeswarm overlaid on a violin plot with custom interaction, you are stuck. With D3, every mark you can draw in SVG or Canvas, you can drive from data. The tradeoff is that you are responsible for more decisions, which is why understanding the underlying system, the DOM, SVG, and the coordinate system, is not optional background knowledge. It is the foundation everything else rests on.

What's Actually Happening.

The DOM: a live tree the browser maintains.

Every web page exists in memory as a tree of objects called the Document Object Model. When your HTML file contains:

the browser parses that markup and builds a tree: a Document node at the root, containing an HTMLBodyElement, which contains an SVGSVGElement, which contains an SVGRectElement. Each node is a live JavaScript object. You can reach into that tree from JavaScript, change an attribute, and the browser repaints, no page reload, no framework diffing algorithm. The change is immediate.

That is what D3 does. It reaches into the DOM tree. Every D3 operation ultimately calls the same browser APIs you could call yourself: document.querySelector, element.setAttribute, element.appendChild. D3 adds selection semantics and data binding on top, but the underlying machinery is the browser's own DOM API.

SVG: a drawing vocabulary inside the DOM.

SVG (Scalable Vector Graphics) is an XML vocabulary that the browser understands as part of the DOM. Unlike a element, which is just a raster bitmap the browser draws and immediately forgets, every SVG shape is a DOM node you can inspect, style, and attach event listeners to. That is why D3 defaults to SVG: the elements stay in the tree and remain individually addressable.

The key SVG elements you will use constantly:

A element is particularly useful. It has no visual representation of its own, but you can apply a to it and every child shifts by that offset. You will use constantly to group related marks and apply shared transforms, especially for axes.

The SVG coordinate system.

This is where almost every beginner trips. In SVG, the origin is the top left corner, and the y axis points downward. Moving right increases x. Moving down increases y. This is the opposite of the math class coordinate system where y grows upward.

Why? SVG inherits its coordinate system from text layout. Text on a screen starts at the top left and flows down, line by line. The system was designed for that flow, not for plotting equations.

The practical consequence: if you have data values and you want taller bars to reach upward visually, you have to think carefully. A bar with value that should be tall in a tall SVG does not start at. It starts at (the top of the bar from the top of the SVG) and extends down to (the bottom). In formulas, and the height attribute of the equals the bar height.

This is not a quirk you work around once. It is the coordinate system. Every chart you draw in SVG will involve this arithmetic. Internalizing it now saves hours of debugging later.

D3 as a collection of modules.

D3 is not a monolith. The library is split into many focused packages, each responsible for one concern. A few of the most important:

When you install the full d3 package via npm, you get all of these bundled. When you load D3 from a CDN with a single tag, you also get everything. But you can import only what you need, in a production build, importing only and rather than the full bundle significantly reduces the bytes you ship.

This modular design reflects a philosophy: D3 should be composable. You use the parts that fit your problem and ignore the rest. In this lesson we only need, the module that gives you.

Loading D3: two paths.

Path 1: Script tag (fastest to start)

Using the variant from the CDN loads the ES module build, which supports tree shaking in your browser's module system. You can also load the UMD/IIFE build, which attaches d3 as a global variable, check the D3 documentation for the current recommended CDN snippet for whichever major version you're on.

Path 2: npm + bundler (for real projects)

Then in your JavaScript:

Or import the full namespace:

The npm path integrates with Vite, Webpack, Rollup, or any modern bundler and lets you tree shake away the modules you do not use. For anything beyond a quick prototype, this is the way to go.

What actually does.

takes a CSS selector string (or a DOM node directly) and returns a Selection object. A Selection is D3's core abstraction, a wrapper around one or more DOM nodes that adds a fluent API for reading and writing their attributes, styles, and content.

svg here is not the raw SVGSVGElement. It is a D3 Selection object that contains that element. When you call on it, D3 calls on every node inside the selection, in this case, just one.

The chaining grammar:

Each method on a Selection returns the same Selection, so you can chain calls. This is not magic, it is the ordinary JavaScript fluent interface pattern (also called method chaining). Every, call on a Selection returns this.

is slightly different: it appends a new child element to each node in the selection and returns a new Selection wrapping those children. So after:

rect is a Selection containing the newly created element, not the. From that point, chaining on rect sets attributes on the rectangle.

The Workflow (copy this).

Here is the exact sequence to follow when building your first SVG element by hand and then via D3:

1. Create an HTML file with an inline element

Give the SVG a fixed width and height. Think of the as your canvas, it defines the coordinate space you draw into. For learning, hardcoded pixel values are fine.

2. Add a element directly in the HTML

No JavaScript, no D3. Just raw SVG markup. Set x, y, width, height, and fill by hand. Open the file in a browser. You should see a colored rectangle. Congratulations, that is a bar chart with one bar.

3. Reason through the coordinates

Pick a bar that represents a value. Suppose your chart is tall and your bar represents the value on a scale that tops out at. The bar should be tall and sit at the bottom. Calculate. The rect starts at and has. Confirm that matches what you see.

4. Open DevTools and inspect the element

In Chrome or Firefox, right click the bar and choose Inspect. Find the node in the Elements panel. Try editing an attribute directly in DevTools, change fill to or width to. Watch the visual update immediately. This is proof that SVG elements are live DOM nodes.

5. Remove the from the HTML

The SVG is now empty. Your next task is to recreate the same rect using JavaScript.

6. Add a block and import D3

7. Use and append to create the rect

Chain calls to set the same attributes your hardcoded markup had:

8. Verify in DevTools

Inspect the SVG. You should see the node in the DOM tree, placed there by JavaScript. Its attributes should match what you set. The visual output should be identical to Step 2.

9. Optionally, do the same with the raw DOM API

Replace the D3 code with:

This produces exactly the same result. D3 wraps this verbosity. Understanding the equivalence is the whole point of this lesson.

Produce the Artifact.

Below is a complete, self contained HTML file. It begins with the hardcoded, which you comment out after inspecting it. Then the script block recreates the same rect via D3. Read every line, run it, and compare the two outputs in DevTools.

What to do with this file:
Save it as index.html and open it in a browser.
You should see two identical blue bars side by side, one from raw markup, one from D3.
Open DevTools (F12), go to the Elements panel, and expand both elements. Confirm the nodes are present and identical.
In the raw SVG, try editing y from to directly in DevTools. The bar jumps to the top. Now change it to. The bar shrinks. You are directly manipulating the DOM.
In the Console panel, type: and press Enter. The bar in the second chart turns red. This is live DOM manipulation from the console, exactly what D3 does programmatically.

Pitfalls.

Pitfall 1: Forgetting createElementNS when using the raw DOM API.

SVG elements live in a different XML namespace than HTML elements. If you call, the browser creates an HTMLUnknownElement, not an SVGRectElement, and it will not render. You must use.

D3 handles this for you. When you call, D3 detects that the parent is an SVG element and automatically uses the SVG namespace. This is one of the first real conveniences D3 provides over raw DOM code.

Pitfall 2: Confusing attr and style.

D3 has two methods for setting visual properties: and.
sets the SVG attribute fill. This works fine for SVG presentation attributes and is the idiomatic D3 approach for SVG geometry and basic styling.
sets the element's inline CSS style. Inline styles have higher specificity than attributes and will override your stylesheet.

For geometry attributes (x, y, width, height, r, cx, cy) always use. For styling you might want to control from CSS, opacity, cursor, prefer or a CSS class. For SVG presentation attributes like fill and stroke, either works, but is conventional and gives your CSS rules a chance to override via a class.

Pitfall 3: Confusing the y coordinate with "value".

Beginners often set and end up with a chart where small values produce tall bars (starting near the top of the SVG) and large values produce short bars (starting near the bottom). The fix is the formula. Bars always grow from the bottom of the SVG upward.

A concrete example: chart is tall, values range.

When you introduce D3 scales in Lesson 4, a scaleLinear will handle this calculation for you, but only if you understand why you're doing. Scales do not eliminate the coordinate system; they encode it.

Pitfall 4: changes what the chain targets.

This one bites everyone at least once. Consider:

versus:

Once you call, you are working with the child selection. If you need to keep a reference to the parent and the child, assign them to separate variables:

Pitfall 5: Loading D3 with a plain tag, not a module.

If you write:

Classic tags cannot use ES module import syntax. Either use for ESM imports, or use the UMD CDN build (which attaches d3 as a global variable) with a classic script tag. Check the current D3 documentation for the exact CDN URLs and recommended loading pattern for your use case.

Pitfall 6: Forgetting that the SVG needs explicit dimensions.

An without width and height attributes (or CSS dimensions) may render at a default size of or collapse entirely depending on the browser and context. Always set explicit dimensions on your root. In later lessons you will learn to derive these from the container element dynamically; for now, hardcoding is correct.

Terms Used.

DOM (Document Object Model)
The browser's in memory tree representation of an HTML or XML document. Every tag in your markup becomes a node in this tree. JavaScript can read and write any node directly; changes take effect immediately in the rendered page.

SVG (Scalable Vector Graphics)
An XML based vocabulary for describing two dimensional graphics. SVG elements are part of the DOM, so each shape is a live, individually addressable object, unlike canvas pixels, which the browser does not retain.

Selection
D3's core abstraction. A Selection wraps one or more DOM nodes and exposes a chainable API (attr, style, text, on, append, data, etc.) for reading and writing them in bulk.

The entry point to D3's selection system. Accepts a CSS selector string or a DOM node; returns a Selection wrapping the first matching element.

Like but wraps all matching elements in one Selection. Not used in this lesson but introduced here because it appears constantly from Lesson 2 onward.

Sets an HTML/SVG attribute on every node in the Selection. Returns the same Selection, enabling chaining. With no value argument it reads the attribute instead.

Sets an inline CSS style property on every node in the Selection. Higher specificity than for presentation properties.

Creates a new element of the given tag name as a child of each node in the Selection, then returns a new Selection wrapping those created children.

SVG coordinate system
The space in which SVG elements are positioned. Origin is the top left corner of the element. x increases to the right; y increases downward.

Namespace (XML)
SVG elements require the namespace URI to be interpreted as SVG rather than HTML. D3 handles namespace inference automatically when appending to SVG parents.

The SVG element for a filled rectangle. Positioned by x (left edge) and y (top edge); sized by width and height.

(group)
An SVG grouping element with no visual output of its own. Used to organize related marks and apply shared transforms (e.g., ).

Presentation attribute
An SVG attribute that controls visual appearance, fill, stroke, opacity, etc. These can be overridden by CSS. D3's sets them.

Fluent interface / method chaining
A pattern where methods return the object they were called on (this), enabling a sequence of calls to be written as one unbroken expression. D3 uses this throughout.

ES module
A script tag mode that enables the import/export syntax of modern JavaScript. Required when loading D3 via ESM CDN builds.

Going Deeper.

Immediate next step, the D3 source
Open in a browser and read the file. It is short. You will recognize the namespace detection logic and the element.setAttribute calls inside D3's own implementation. Seeing the wrapper stripped away makes the abstraction concrete.

SVG coordinate system, practice exercise
Draw five elements at x values of, all with and. Now draw the same five rects but make them "grow from the bottom" of a tall SVG by setting for each. Try changing heights dynamically in DevTools.

viewBox and responsive SVGs
Everything in this lesson uses fixed pixel dimensions. In real charts you want SVGs that resize with their container. The viewBox attribute and preserveAspectRatio are how SVG handles this. This topic returns properly in Lesson 10 (Responsive, Reusable Chart Components), but it is worth reading the MDN article on viewBox now so the concept has time to settle.

What comes next, Lesson 2
The next rung, Selections: Grabbing Nodes and Setting Attributes, goes deep on the Selection object you just touched. You will learn selectAll, how selections handle multiple nodes in parallel, the difference between attr and property, and how to attach event listeners, all of which are prerequisites for the data join in Lesson 3. The mental model to carry forward: a Selection is a set of nodes that you can command as a unit. Right now you have worked with sets of one. Next, you work with sets of many.


Part 6. Selections And Setting Attributes.

Selections: Grabbing Nodes and Setting Attributes.
The selection is D3's cursor: every attribute, style, and text change flows through it, and chaining keeps your intent readable top to bottom.

Tier: Beginner Lesson handle: Select an existing SVG, append a group of three hardcoded circles, and set their radius, fill, and position purely through chained / calls, proving you can drive the DOM from a selection without yet using data.

Intuition.

Imagine you are a lighting director on a theatre stage. You do not walk up to each bulb individually and rewire it. Instead you point a control board at a group of fixtures, the spotlights over stage left, say, and you turn a single knob that dims all of them at once. You never touched the bulbs. You spoke to a representation of them.

That control board is D3's selection.

A selection is an object that holds references to one or more DOM nodes. Once you have it, every method you call, propagates to every node in the group simultaneously. You do not write a loop. You do not query the DOM again. You just keep calling methods on the same object, stacking changes in a readable chain that reads almost like a sentence: "Take these circles, set the radius to 30, fill them steelblue, move them to x=100."

The second intuition worth building right now is that the chain does not return different objects at each step. Almost every D3 selection method returns the same selection so that the next method has something to call on. This is called method chaining and it is the grammatical backbone of all D3 code. Once you see it, you see it everywhere.

What's Actually Happening.

The Selection Object.

When you write:

D3 queries the live DOM for the element with and wraps the result in a Selection object. Internally a selection is a nested array of arrays, groups of nodes, with a parent tracking context, but you almost never interact with that structure directly. What matters is that the object exposes a rich API of chainable methods.

returns a selection containing at most one node, the first match. returns a selection containing all matching nodes. Both accept any valid CSS selector string, or an actual DOM node/NodeList if you already have one from vanilla JS.

Selections can also be scoped, called on an existing selection rather than on d3 itself, which limits the search to descendants of the nodes already in the selection:

This is the pattern you will use almost exclusively in practice. It keeps queries local and predictable., SVG and HTML Attributes.

sets an attribute on every node in the selection. Attributes are part of the markup itself, things like cx, cy, r on a circle, or d on a path, or width and height on an SVG element. They are the structural properties of the element.

When you call with two arguments (name and value), it sets the attribute and returns the selection, so the next call chains directly. When you call with only a name, it gets the current attribute value and returns a string (not the selection), so you cannot chain after a getter., CSS Properties.

sets an inline CSS style on the element. Visual presentation properties, color, font, opacity, stroke width, generally live here, though there is overlap with SVG's own presentational attributes (more on that in the Pitfalls section).

The third optional argument to is a priority string  for edge cases you will rarely need.

and.

For text bearing elements like, or any HTML element:

Prefer unless you genuinely need to inject markup.

is a toggle helper for CSS classes. The second argument is a boolean. It is smarter than manually concatenating class strings because it leaves other existing classes untouched.

is for DOM properties, the live JavaScript object state that does not always map 1:1 to an attribute. The canonical example is elements: value is a property (reflects current user input), while the value attribute is only the initial value. Use when you need to interact with form controls or other mutable DOM state.

and.

creates a new child element of the given type, inserts it as the last child of each node in the selection, and returns a new selection pointing at the appended elements. This is the first point in the chain where the selection changes, after, all subsequent calls act on the newly created elements, not the parent.

is the inverse: it detaches every node in the selection from the DOM and returns the detached selection.

Like, but takes a second argument, a CSS selector for the sibling before which to insert.

This matters when z order (paint order) is important, since SVG paints elements in document order.

The Workflow (Copy This).

Here is the canonical sequence for placing hardcoded shapes with D3 selections. Follow these steps in order.

1. Create an HTML file with an SVG element.

You need a target node before D3 can select anything.

Always load D3 before your own script. Check the D3 releases page for the current version number, do not hard code a version you read somewhere without verifying.

2. Select the SVG from JavaScript.

Open the browser console and type, you will see the actual DOM element. This is how you verify a selection grabbed what you intended.

3. Append a group element to act as a container.

is SVG's grouping element. It has no visual presence itself but accepts a transform attribute that shifts all its children at once. Wrapping your shapes in a and translating it is the seed of the margin convention you will formalize in Lesson 4.

4. Append three circles inside the group.

Here is where chaining does real work. Each returns a selection of the new element, and every call after it configures that element before you move on.

Notice the third circle uses instead of for its fill. Both work, for now. The Pitfalls section explains when they diverge.

5. Open the file in a browser and inspect the DOM.

Right click any circle, choose "Inspect". You will see in the Elements panel, exactly as if you had typed it by hand. D3 produced real DOM nodes, there is no virtual layer between what D3 wrote and what the browser rendered. This is the key fact from Lesson 1 made concrete.

6. Experiment with and.

Add a label near each circle to practice:

Toggle a CSS class to change visual state without touching inline styles:

Produce the Artifact.

Below is the complete chart.js for this lesson. It produces an SVG with three styled circles and three text labels, all placed with chained selections. Type it out rather than copy pasting, the muscle memory of the chain syntax is the point.

Add this to your HTML's to make visible:

When you load the page you should see three circles of different sizes and colors, each labeled, with the third circled in gold. Every visual property was set from JavaScript, the SVG markup you wrote was nothing but.

What to verify.
Open DevTools Elements panel. Each should have cx, cy, r, and either a fill attribute or an inline, matching exactly which method you used.
The element should have.
The third circle should have in the markup.
Removing from chart.js (or changing the id to a nonexistent element) should produce no visible output and no error, D3 silently returns an empty selection rather than throwing.

Pitfalls.
vs, they both work until CSS enters the picture.

SVG defines fill, stroke, opacity, and a handful of others as presentational attributes that can be set either as attributes or as CSS properties. Both work, and the result looks identical in most cases.

The difference matters when stylesheets are involved. CSS specificity always wins over presentational attributes. If your stylesheet says and you try to override it with, steelblue will lose. But adds an inline style, which beats a class rule.

The practical guidance: use for geometry and structure (cx, cy, r, d, transform). Use for visual presentation, especially anything you might want to override from CSS. Be consistent within a project.
with only one argument returns a string, not the selection.

If you need to read a value out mid chain, save the selection to a variable first, then read from it separately.
d3.select vs d3.selectAll, the silent wrong count bug.

returns a selection containing one element (the first match), even if a hundred elements exist. Calling on it will only change one. If you meant all of them, use.

This bug is silent and partial, some elements change, most do not, which makes it easy to miss in a small example and maddening to track down in a large one.
changes what the chain is targeting.

This catches beginners constantly:

The chain after targets the new child, not the parent. Keep track of which variable holds which selection.
Forgetting units on style values.

values for SVG geometry (cx, cy, r) are unitless numbers, SVG user units, which in an unscaled SVG equal pixels.

values for CSS properties often require explicit units:

For SVG presentation attributes used via, unitless numbers are valid per the SVG spec. For layout related CSS properties (width, height, ), always include the unit string.
Trying to select elements that do not exist yet.

If your script runs before the DOM is parsed, returns an empty selection (no nodes). The chain will not throw, it just silently does nothing, and you will spend twenty minutes wondering why the SVG is empty.

Fix: always place your tags at the end of (after the SVG), or wrap your code in a DOMContentLoaded listener. The HTML template in the Workflow section above demonstrates the correct placement.
on a non text element has no visible effect.

elements do not render text content. If you call on a circle selection, the string goes into the DOM's textContent but SVG ignores it. Use a sibling element positioned near the circle for labels.

Terms Used.

Selection
The core D3 object, a wrapper around one or more DOM nodes that exposes a chainable API for reading and writing attributes, styles, properties, and content.

Returns a selection of at most one DOM node matching the CSS selector. Returns an empty selection (not an error) if nothing matches.

Returns a selection of all DOM nodes matching the CSS selector, in document order.

Method chaining
A programming pattern where each method returns the object it was called on (or a related object), enabling consecutive method calls in a single expression without intermediate variables.

Gets or sets an HTML/SVG attribute on every node in the selection. When called as a setter, returns the selection (chainable).

Gets or sets an inline CSS style on every node in the selection. When called as a setter, returns the selection (chainable).

Gets or sets the textContent of every node in the selection.

Adds (true) or removes (false) one or more CSS class names from every node in the selection. Does not disturb other existing classes.

Gets or sets a DOM property (not attribute), used primarily for form input state (value, checked).

Creates and inserts a new child element of the given tag inside each node in the selection. Returns a new selection targeting the appended elements.

Detaches every node in the selection from the DOM. Returns the (now detached) selection.

Like but inserts before the first sibling matching the before selector.

Presentational attribute
An SVG attribute (fill, stroke, opacity, etc.) that is functionally equivalent to the corresponding CSS property, but lives in the element's attribute list rather than its style block. Can be overridden by CSS.

Scoped selection
A selection created by calling or on an existing selection rather than on d3 directly, limiting the DOM search to descendants of the parent selection's nodes.

Empty selection
A selection containing zero nodes. D3 returns empty selections instead of throwing when a query finds nothing. All chained methods on an empty selection are no ops.

Going Deeper.

The attr/style decision in production code.

In real codebases you will often see a project wide convention: geometry attributes (cx, cy, r, d, x, y, width, height, transform) go through, while visual presentation (fill, stroke, opacity) goes through either or a stylesheet. The stylesheet approach centralizes theming; the inline style approach keeps all state in JavaScript where transitions can interpolate it. Lesson 7 (Transitions) will make the tradeoff concrete, because D3's transition engine can interpolate values but requires explicit configuration to interpolate values that are colors or lengths.

Reading back values.

Both and work as getters when called with one argument. as a getter has a second optional argument, true, that requests the computed style (resolved after stylesheets) rather than just the inline value. This is occasionally useful for measuring an element that has no inline style.

The and patterns.

executes a function once per node in the selection, receiving the node's datum (data), index, and the full group. It is the escape hatch when a chained expression is not expressive enough. executes a function once on the entire selection, the pattern used for D3 components and generators (axes, brushes, zooms) throughout the intermediate lessons.

From selectAll to the data join.

Every selectAll in this lesson selected elements that already existed. In Lesson 3 you will call selectAll on elements that do not exist yet, an empty selection, and then bind data to it. D3 computes the difference between the data array and the empty selection and hands you an enter selection of placeholder nodes ready to receive a. That mechanism, the data join, is D3's central contribution to declarative DOM programming, and everything in this lesson is the vocabulary you need to read it fluently.
Next up, Lesson 3: The Data Join (enter / update / exit). You already know how to grab a selection and set its attributes. The next rung teaches you to bind an array of data to a selection so that one datum drives one element, and so that adding, removing, or changing data automatically produces the right DOM mutations without a manual loop.


Part 7. The Data Join Enter Update Exit.

The Data Join: enter / update / exit.
D3's central mental model: Stop thinking "loop and append", think declaratively about the correspondence between data and DOM.

Tier: Novice Lesson handle: Render a bar chart from an array, redraw with a changed array, watch enter/update/exit handle the diff automatically via a key function.

Intuition.

Imagine you run a small café with a chalkboard menu. Every morning you write today's specials on the board, maybe five items. The next morning some items are gone, some are the same, and a new one appeared. You have three jobs:
Erase the items that are no longer on the menu.
Update the price or description of items that carried over.
Write the brand new items that weren't there before.

You do not erase the whole board and rewrite everything from scratch, because that wastes chalk, loses the context of what changed, and makes it hard for a customer watching to follow along.

D3's data join is the chalkboard algorithm. You hand it your new list of specials (the data array) and it figures out, for each DOM element already on screen, whether that element corresponds to a datum that still exists, a datum that is new, or a datum that has left. It hands you back three sub selections, enter, update, and exit, each scoped to exactly the elements that need that kind of work. You write the logic for each case once, and D3 applies it only where needed.

This is why experienced D3 practitioners say the library is declarative. You declare what the document should look like for each datum. D3 resolves the difference between what is already there and what should be there. You never write a loop that counts existing bars and decides whether to add or remove one.

The payoff is not just cleanliness. It is object constancy, when a bar represents "Sales in March" and you add new data, that bar does not disappear and reappear in a new position. It moves. The viewer's eye can follow it. That is only possible if D3 knows which DOM element maps to which datum across redraws, and that requires a key function, which this lesson covers in full.

What's actually happening.

Binding data to nodes.

When you call on a selection, D3 does two things simultaneously:
It assigns each element in array to a node in the current selection, storing the datum as a special data property on the raw DOM node.
It computes a join, a diff between the new data array and the existing bound data, and produces three derived selections.

After this call, selection itself is the update selection: nodes that existed before and have a matching datum in the new array. From it you can also retrieve, a placeholder selection for data items that have no existing DOM node yet., a selection of DOM nodes whose bound datum is no longer in the new array.

Nothing visible happens yet. You have only computed the diff. You decide what to do with each part.

How matching works: index vs. key.

By default D3 matches by position. Datum at index 0 goes to the first node, datum at index 1 to the second, and so on. This is fast and sufficient for static charts, but it breaks object constancy. If your array goes from to (A removed, D added), index matching assigns "B" to the first node that previously held "A". The bar does not smoothly slide; it snaps to a new label. Worse, if you animate, the wrong bar animates.

The fix is a key function, a second argument to:

The key function receives a datum (or, for existing nodes, the node's previously bound datum) and returns a string identifier. D3 uses these strings as a dictionary: it matches existing nodes to new data items by key, not by array position. A node whose key is not in the new data moves to exit. A datum whose key has no existing node generates an enter placeholder. A datum whose key matches a node goes to update.

This single decision, index join vs. key join, is the source of most confusing D3 behavior beginners encounter when data changes.

The three selections in detail.

A DOM node's life across repeated data joins, enter creates it, update keeps it in sync, exit removes it.

Enter selection

Each enter placeholder is a virtual node. It does not exist in the DOM yet. You call on it to create the real element:

After, the enter selection contains real elements. Attributes set here are the initial state, think of it as setting the starting position before any transition.

Update selection

The update selection (the raw result of ) contains nodes that persisted across the redraw. They already have the right element type; you only need to adjust attributes that reflect the changed data:

You do not need to re append. The element is already there; you are just repositioning it.

Exit selection

Exit contains DOM nodes with no corresponding datum. The simplest thing is to remove them:

But you can also fade them out, shrink them to zero height, or slide them off screen before removing, the exit selection is just a normal D3 selection, so any attribute or transition works on it.

The modern shorthand.

D3 (version 5+) introduced as a convenience wrapper. In its simplest form it calls enter/append, removes exits, and merges update with enter so you write shared logic once:

This is excellent for static charts or charts where enter and update should look identical. When you need different behavior per phase (e.g., new bars fade in from zero height, exiting bars fade out), pass separate callbacks:

The three callback form gives you the full power of the classic pattern with a cleaner structure. The return value is the merged enter and update selection, so attributes chained after it apply to both new and surviving elements.

Where lives in the DOM.

When you call on an enter selection, D3 inserts elements before the next sibling of the enter placeholder's parent. In practice this means new elements appear at the end of the container by default. If order matters (e.g., for stacked bars or layered elements), you can use, or manage insertion order explicitly. For simple bar charts this rarely matters.

The merge pattern (classic, pre join).

Before existed, the canonical pattern was:

combines an enter selection with an update selection into one. You will see this pattern throughout older codebases and Stack Overflow answers. Understanding it prevents confusion when you read existing D3 v4/v5 examples.

The workflow (copy this).
Set up your container once. Append an and a for the chart body outside your render function. This structure does not change between redraws.
Write a function. Everything inside it assumes it may be called repeatedly with different arrays.
Rebuild your scales inside render. The domain changes with the data; the range stays fixed. Call and at the top of render.
Run the join with a key function. The key function is what buys you object constancy.
Handle exit first (optional but conceptually clean). Remove stale elements before inserting new ones to avoid duplicate key collisions on the DOM.
Use or the merge pattern to handle enter and update together. Set all data driven attributes: x, y, width, height.
Call render a second time with different data. Open the browser's element inspector and watch which elements appear, disappear, and move. This is the moment the mental model clicks.
Add a key mismatch test. Change the key function to (index based). Call render with the same two arrays. Observe that bars do not track their datum, every bar looks like it updated, but the mapping is wrong. Then restore the name based key and observe the difference.

Produce the artifact.

Below is a self contained HTML file. Open it in a browser. Click the button to swap datasets. The bar chart redraws; bars for names that appear in both datasets slide to new positions, new bars appear, and removed bars vanish.

What to observe.
Open DevTools Elements panel before clicking the button.
The for "Beta" and "Gamma" are the same DOM nodes after the swap, their y and height attributes change, but the element is not removed and re added. Watch the node highlight in the inspector.
The elements for "Alpha" and "Delta" disappear from the DOM entirely.
Two brand new elements appear for "Epsilon" and "Zeta".
Now temporarily change the key function from to. Click the button again. Notice that the DOM nodes do not leave and enter, they all land in update. "Alpha"'s bar takes on "Beta"'s data, and so on. The labels jump without regard for which name is which. That is the index join bug.

Extend it.

After you have the basic version working, try these:
Add a third dataset with entirely different names. Call on a second button click. Confirm that all current bars exit and all new bars enter.
Sort the data array before passing it to render. The key function ensures bars track their datum regardless of array order, verify that the for "Beta" stays "Beta" even when "Beta" is at index 0 in one dataset and index 2 in another.
Push a new item into the current dataset and call render again without a button, just from the console. Expose render on window to enable this.

Pitfalls.

Forgetting the key function.

Symptom: Bars seem to update but the labels are wrong, or bars animate to the wrong positions when data is reordered.

Why it happens: Without a key function, D3 matches by index. Adding an item at the front of the array shifts all subsequent items into the "wrong" DOM node.

Fix: Always pass a key function when your data has natural identities. Reserve index matching for data with no stable identity (anonymous histogram bins, etc.).

Selecting the wrong element type.

Symptom: Every redraw appends more and more elements. The chart doubles in size.

Why it happens: selects all elements inside g, including axes tick marks (which are also elements in some D3 axis implementations). The join compares your data against axis rects, finds mismatches, and appends duplicates.

Fix: Scope your selections with a class. Then your enter appends rect.bar, and the selectAll only targets those. Never use a bare tag selector for joins in a complex SVG.

Operating on enter when you mean update (and vice versa).

Symptom: Newly added bars are missing attributes (appear at 0,0 with no height), or survivors do not reposition when data changes.

Why it happens: Setting attributes only on enter means survivors never update. Setting them only on the update selection means new elements never get initialized.

Fix: Use for the simple case so enter and update receive the same attribute logic. Use the three callback form only when the two phases need genuinely different behavior. When using the classic pattern, always call before setting shared attributes.

Mutating the data array between renders.

Symptom: The join behaves unpredictably; some elements do not exit when they should.

Why it happens: D3 reads bound data off the DOM nodes (node. data ). If you mutate your source array in place (e.g., ), D3 compares the mutated array against the (now also mutated) bound data and may find no difference.

Fix: Treat data arrays as immutable. Produce a new array for each render. Mutation bugs are especially common when using JavaScript sort in place, use to avoid them.

Calling on an empty selection vs. a populated one.

Symptom: On the first call everything works. On the second call nothing updates.

Why it happens: If you re create the or element on every render, the selectAll finds nothing, and all data goes to enter every time. There is no continuity.

Fix: Create the container once outside the render function. The selectAll inside render will find the elements from the previous call and correctly compute the diff.

Not handling exit.

Symptom: Old bars remain on screen after the data shrinks.

Why it happens: The exit selection is returned but you never act on it. D3 does not auto remove; you must explicitly (or otherwise handle) exit nodes.

Fix: At minimum. If you want a visual farewell, animate first, then remove from inside a handler or a transition's promise (covered in L07).

The label and bar going out of sync.

Symptom: After a swap, bars are in the right place but labels float at old positions, or vice versa.

Why it happens: Two separate joins, one for rect.bar, one for text.label, each need their own key function. If you give them different keys (or forget the key on one), they track different datum identities.

Fix: Use the same key function for every join that represents the same conceptual data item. A helper function defined once prevents drift.

Terms used.

data join
The process of reconciling a new data array against existing DOM nodes to produce enter, update, and exit selections. The join is initiated by calling on a selection.

enter selection
The subset of the data array that has no corresponding DOM node. Calling on it creates the missing elements.

update selection
The DOM nodes that have a matching datum in the new data array. This is the direct return value of. These nodes already exist and need their attributes refreshed.

exit selection
The DOM nodes whose bound datum is absent from the new data array. Retrieved via. These nodes should be removed or animated away.

key function
A second argument to that returns a string identifier for each datum (and for each existing node's bound datum). D3 uses these strings to match data to nodes by identity rather than position, enabling object constancy.

object constancy
The perceptual principle that a visual mark representing a data item should be the same physical mark across redraws. When a datum's bar slides rather than disappears and reappears, the viewer can track what changed. Requires a key function.

A D3 convenience method that wraps the enter/exit/merge pattern. In its one argument string form it appends the named element on enter, removes on exit, and returns a merged enter+update selection. In its three callback form it gives explicit control over each phase.

Combines two selections into one. Used in the classic pre join pattern to combine the enter selection (after ) with the update selection so a single chain of attribute setters applies to both.

data
The property D3 writes on raw DOM nodes to store bound data. You can read it in DevTools ($0. data ) to inspect what a node is bound to. Understanding this property demystifies how D3 "remembers" data between renders.

index based join
The default matching strategy: datum at index i matches the node at position i in the selection. Fast, but breaks object constancy when the array order changes.

Going deeper.

The data join is the load bearing foundation under everything else in D3. Every lesson from here on calls, scales feed the axes, shape generators consume per element data, transitions animate between join phases. The more fluent you are here, the faster every subsequent rung lands.

Practice drill: Take a static bar chart you already have (from L02) and deliberately add and remove items from the dataset by wiring up two buttons: "+ item" and " item". Watch the join handle it. Time yourself until you can write the join from memory without consulting docs.

Read: The D3 documentation for selection.data, selection.join, and selection.enter. Mike Bostock's 2012 essay "Thinking with Joins" is the original articulation of this mental model and remains the clearest explanation of why the three phase structure exists. Search "Thinking with Joins Bostock", it is short and worth reading twice.

Next rung, L04: Scales. Once you can think in data joins, the next gap is the mismatch between data units (sales figures, dates, category names) and pixel coordinates. Scales are the pure functions that bridge those worlds. You will learn scaleLinear, scaleBand, scaleTime, and scaleOrdinal, and you will internalize the margin convention that gives your axes room to breathe, eliminating every magic number pixel offset from your code.


Part 8. Scales Mapping Data To Pixels.

Scales: Mapping Data to Pixels.
The unit translator: Scales are pure functions that convert data values into screen coordinates, and back, so you never hard code a pixel again.

Tier: Novice Lesson handle: Replace every hardcoded coordinate from rung 3's bar chart with a band scale for the categories and a linear scale for the values, and add the margin convention so the drawing area has room for labels.

Intuition.

Imagine you are a cartographer given a satellite photograph of a country 3,000 kilometres wide. Your paper is 30 centimetres wide. Every feature on that photograph needs to land somewhere on your paper, and the rule that converts "3,000 km real world" into "30 cm paper" is your scale. The rule is simple, divide by 100,000, but without it, every single measurement you make would require you to do that division by hand, every time, scattered across your code.

D3 scales are that cartographic rule, promoted to a first class object.

They take two descriptions: the domain (the world the data lives in, "0 to 1,000 units sold") and the range (the world you are drawing in, "0 to 480 pixels"). Once you hand those in, the scale is a function you call with any data value and receive the pixel coordinate back. That is it. No arithmetic anywhere else in your chart code.

The power becomes obvious the moment your data changes. If next week sales peak at 1,200, you update the domain in one place and every bar, axis, gridline, and annotation that uses that scale corrects itself automatically. The magic is not special, it is just the ordinary magic of removing repeated calculations into a single named function.

D3 provides a family of scales because "map X to Y" has many flavours: continuous numeric data, calendar time, logarithmic data, categorical labels, and colour. Each scale family handles the math appropriate to its type while exposing the same basic interface: call it with a domain value, get back a range value.

What's actually happening.

Domain and range.

Every scale is created with two descriptions:
Domain: the extent of your input data. For a dataset of monthly temperatures ranging from −5 to 38 degrees, the domain is.
Range: the extent of your output. If your chart's plot area is 400 pixels tall and you want zero at the bottom (SVG y increases downward), the range is.

The scale interpolates between those endpoints. For continuous scales, points between the domain bounds map to proportionally interpolated range values. For ordinal scales (categories), there is no interpolation, each discrete input maps to one discrete output.

The scale families.

is the workhorse. It maps numbers to numbers along a straight line. If the domain is and the range is, then returns. Use it for quantities that grow arithmetically: counts, temperatures, percentages.

is a linear scale that understands JavaScript Date objects in its domain. It handles daylight saving time, leap years, and formatting for you. Use it whenever your x axis is a timeline.

applies a logarithmic transformation before the linear mapping. Values near zero are spread out; large values are compressed. Use it when your data spans multiple orders of magnitude, populations of cities, earthquake magnitudes, financial data where a 1 % change at $1 and a 1 % change at $1,000 are equally meaningful.

is a power scale with exponent 0.5. Its canonical use is encoding quantitative data as the area of a circle rather than its radius. Because area grows as the square of radius, naively mapping a value to radius produces visually misleading circles, a value twice as large appears four times as big. A square root scale corrects that. Set explicitly (or just use scaleSqrt) and map data to radius; the areas will be proportional to the data.

is for categorical data along a spatial axis, the x axis of a bar chart where each bar belongs to a labelled category. You give it an array of category names as the domain and a pixel range. It divides the range into equal bands, one per category, with optional padding between and around them. It returns not a single pixel but the left edge of the band; use to learn the band's width.

is like scaleBand but places a single point at the centre of each band rather than allocating a full band width. Use it for dot plots and line charts with categorical x axes where each category is a tick, not a bar.

maps discrete domain values to discrete range values, with no concept of spatial ordering. Its most common use is colour: map category names to a palette of hex strings. If the domain has more values than the range, it cycles through the range.

and map a continuous numeric domain to a colour interpolator. They are used for heatmaps and choropleth maps where a number should become a colour smoothly.

Calling on a continuous scale expands the domain outward to round numbers. If your data's max is 973, nice will push the domain to 1,000. This makes axes look human rather than clipped at an awkward value. Call it after you set the domain, before you use the scale.

By default, a scale is not bounded: pass a value outside the domain and it will extrapolate beyond the range. prevents this, any out of domain input is clamped to the nearest domain boundary before mapping. This is useful when user interaction (dragging, zooming) might produce coordinates outside your data's extent.

Continuous scales support which runs the mapping in reverse: give it a pixel coordinate, get back the data value. This is how you implement interaction, when the mouse moves to pixel 230, tells you which date or quantity that corresponds to. Band scales and ordinal scales do not have an invert because their mapping is not one to one in the same way.

Band scale padding.

scaleBand accepts two kinds of padding:
Inner padding (, 0 to 1): the gap between bands as a proportion of the step (band width + gap). At, 10 % of each step is gap.
Outer padding: the margin before the first and after the last band, as a proportion of the step.: shorthand that sets both inner and outer to the same value.

The bandwidth, the actual width each bar occupies, shrinks as padding grows. Access it with.

The margin convention.

SVG's coordinate origin is the top left corner. A naive chart that maps data to the full SVG width and height will draw bars edge to edge with no room for axis labels, tick marks, or titles. The margin convention fixes this by reserving explicit pixel margins on each side and computing a smaller inner rectangle, the plot area, for your data.

You then translate a element by. Everything inside that group uses coordinates relative to the plot area's top left corner. The scales' ranges run from to width and from to height. The axes, drawn later, hang outside the plot area into the margin space. This convention is universal in D3 code; learn to read it on sight.

The workflow (copy this).
Measure your data. Find the min and max (or the unique categories) you need to encode. Use for a pair, or for an ordered list of categories.
Choose the right scale type. Continuous numeric becomes scaleLinear. Dates becomes scaleTime. Log distributed becomes scaleLog. Circle areas becomes scaleSqrt. Bar chart categories becomes scaleBand. Colour by category becomes scaleOrdinal. Colour by quantity becomes scaleSequential.
Establish the margin convention. Define margin, compute width and height, create the SVG element at full dimensions, and append a translated by the margin.
Set domain and range. Domain comes from your data. Range comes from the plot area dimensions. For a vertical bar chart, the y scale's range is (flipped) so larger values map to smaller y coordinates (higher up the screen).
Call on continuous scales you will display as axes. Skip it for scales used only internally (e.g. a radius scale not shown to users).
Replace every hardcoded coordinate. Every x, y, width, height attribute that encodes data should go through a scale call. No magic numbers.
Use for the width of bars from a band scale.
Verify with (optional at this stage, essential in rung 8) that the scale round trips: should return approximately.

Produce the artifact.

Below is a complete, runnable bar chart that replaces the hard coded coordinates from rung 3 with scales and the margin convention. Read every comment; each one explains a decision.

Save this as index.html and open it in a browser. You should see five bars of varying heights, each labelled below with its category name and above with its value. No coordinate in the bar drawing code is a literal number; every position is computed by a scale or derived from one.

What to experiment with.
Change paddingInner from to and watch the bars shrink.
Change one data value to and notice that re rounds the domain, the tallest bar still fits, and the other bars resize proportionally.
Remove and observe that the top of the tallest bar now exactly touches, visually cramped.
Add to yScale and pass in the console, it returns height (the floor) instead of a value above height.
Try instead of, notice that a domain starting at will break (log of zero is undefined); change the domain to and see how the bar heights redistribute.

Pitfalls.

Forgetting to flip the y range.
SVG's y=0 is the top of the screen. If you write for your y scale, higher data values produce larger y coordinates, which means taller bars point downward from the top of the chart, visually correct only for an inverted chart. The standard fix is. Your bar height formula then becomes, which is always positive because equals height and is less than height.

Starting the y domain at something other than zero for bar charts.
A bar chart encodes quantity as length. If the domain starts at, say, 300 and your smallest value is 310, the bar appears nearly full height even though the actual value is only 10 units above the minimum. This is one of the most common ways charts mislead readers. Always start bar chart domains at zero. (For line charts and scatter plots, starting at the data minimum is fine, those encodings are position, not length.)

Using scaleLinear for categorical data.
If you pass an array of strings as the domain of scaleLinear, it will coerce them to numbers, which in JavaScript means NaN for non numeric strings and or for and. You will get bars all piled at x=0. Use scaleBand for categorical x axes.

Forgetting for bar width.
After computing x from scaleBand, new learners often hard code the bar width or compute it manually as. This ignores padding and will produce bars that overlap or have incorrect gaps. Always use.

Not applying the margin translate.
If you forget, your chart draws relative to the SVG's top left corner. The left axis ticks disappear off screen, the bottom labels are clipped, and bars appear to start at the wrong edge. The translate moves the coordinate origin into the plot area so all subsequent drawing is margin aware.

Calling before.
reads the current domain and adjusts it. If you call it before, it operates on the default domain and has no effect. Always set the domain first, then call.

Forgetting that scaleBand does not have.
If you try to reverse map a pixel to a category from a band scale, there is no built in. You need to implement it yourself, typically by comparing the mouse x coordinate against the band's left edge and step width. A common pattern, adjusted for outer padding. (Rung 8 covers this properly.)

Setting the SVG dimensions to the plot area dimensions.
The SVG element must be the outer size (including margins), not the plot area size. If you set instead of svgWidth, the axis ticks drawn outside the plot group will be cropped.

Relying on for a bar chart domain.
returns. For a bar chart, you want the domain to start at 0, not at the data minimum. Use explicitly for bar charts.

Terms used.

Domain
The input space of a scale, described as an array. For continuous scales it is typically. For ordinal and band scales it is an array of the discrete input values.

Range
The output space of a scale, described as an array. For spatial scales it is typically. For colour scales it can be an array of colour strings or a colour interpolator function.

scaleLinear
A continuous scale that maps domain values to range values along a straight line. The most general purpose scale for quantitative data.

scaleTime
A linear scale whose domain contains JavaScript Date objects. It handles calendar irregularities automatically.

scaleLog
A continuous scale that applies a logarithmic transformation before the linear mapping. The domain must not cross zero.

scaleSqrt
A power scale with exponent 0.5. Used to map quantities to circle radii so that areas are proportional to the data.

scaleBand
An ordinal spatial scale that divides a range into equal width bands, one per domain value. Returns the left edge of each band. Essential for bar charts.

scalePoint
Like scaleBand but places a single point at the centre of each notional band. Used for dot plots and categorical line charts.

scaleOrdinal
Maps discrete domain values to discrete range values. Most commonly used to assign colours to categories.

scaleSequential
Maps a continuous numeric domain to a colour interpolator. Used for heatmaps and choropleth maps.

A method on continuous scales that extends the domain outward to round numbers, producing cleaner axis tick values.

A method on continuous scales that prevents extrapolation: input values outside the domain are clamped to the nearest domain boundary before mapping.

A method on continuous scales that reverses the mapping: takes a range (output) value and returns the corresponding domain (input) value.

A method on scaleBand that returns the computed width of each band (after accounting for padding).

Inner padding
On scaleBand, the proportional gap between adjacent bands, expressed as a fraction of the step (band + gap). Set with.

Outer padding
On scaleBand, the proportional margin before the first and after the last band. Set with.

Margin convention
The standard D3 pattern of defining explicit pixel margins (top, right, bottom, left), computing a smaller plot area from the SVG's total dimensions, and translating a group element so all chart drawing uses plot area coordinates.

Plot area
The inner rectangle defined by the margin convention, where data coordinates are drawn. Axes and labels are drawn outside the plot area in the margin space.

Step
On scaleBand, the distance from the start of one band to the start of the next. Accessible via.

Going deeper.

The natural next step after scales is axes: generators that consume a scale and draw the human readable tick marks, tick labels, and axis line that allow readers to decode your chart. Everything you have just learned about domain and range flows directly into axis work, an axis is literally just a wrapped call to the scale's ticks and formatting logic.

What to study now:
and: how to pass your scales into these generators and call them on a element.
and: how to control the number and appearance of tick marks.
Gridlines: a second axis generator with no tick labels and a tick size equal to the plot area height, generated from the same scale you already have.
The relationship between and axis ticks: nice is most important when an axis is present because it ensures the outermost tick coincides with the domain boundary.

The core principle of rung 5 is that axes are just another consumer of scales, not a separate system, which is why building the scales correctly in this rung makes rung 5 feel almost trivial.
Bridge to rung 5: Once you call, the plot area you carefully budgeted with the margin convention will have a real, labelled, human readable axis, and the only code you need to change from this rung is appending two group elements and calling two generators.


Part 9. Axes Gridlines And Ticks.

Axes, Gridlines, and Ticks.
Reference frames are not decorations: An axis is a generator that draws the human readable scaffold your scale already knows about, you just have to call it on a group.

Tier: Intermediate Lesson handle: Attach a formatted left axis and bottom axis to the rung 4 chart by appending a, positioning it with a transform, and calling the axis generator on it, then derive subtle gridlines from the same scale.

Intuition.

Imagine you hand someone a scatter plot with no numbers on either edge. The dots are perfectly positioned, your scale math is correct, but the viewer has no idea what values they represent. The chart is mute.

An axis is the legend of space. It translates screen coordinates back into data units so the viewer's eye can move between the visual mark and a quantity. D3's axis module is a generator: a function that, when called against a group element, stamps the full visual apparatus of an axis, the domain line, tick marks, and tick labels, directly into the DOM, using the scale you already built in rung 4.

The analogy that makes this click: think of a ruler. The ruler does not contain the measurement; the measurement lives in the object being measured. The ruler is the reference device you hold alongside. In D3, your scale is the measurement system. The axis generator is the ruler you attach to the edge of your chart. You built the scale; the axis generator just prints the markings.

This lesson has two payoffs. First, you will see that axes are called, not returned, the function mutates a group element rather than returning a string or node. That calling convention surprises almost every beginner. Second, you will discover that gridlines are not a separate concept; they are an axis with very long ticks, pointed inward. Once you understand that, you will never reach for a gridline plugin again.

What's Actually Happening.

The axis generator object., and each return a function object, not a DOM node, not a string, not a promise. The four variants differ only in where they place tick labels and which direction the ticks point:

When you call that generator against a selection, D3 executes the generator with the selected element as this. The generator then appends or updates, and elements inside that group. Every subsequent call to re renders the axis in place, which is why axes redraw cleanly when you update the scale and call again (essential for transitions in rung 7).

What lives inside an axis group.

After a call, the you passed in contains exactly:

D3 gives the outer group a class of and each inner group a class of. You can target any of these with CSS. The path is styled separately from. This structure is stable across D3 versions, your CSS will survive upgrades.

Positioning with transform.

Scales map data to pixel space, but pixel space starts at in the top left corner of your SVG. The bottom axis belongs at the bottom of the chart area, not at. You position the axis group by setting a transform attribute:

For the left axis you still need a horizontal offset of marginLeft if your SVG coordinate origin is at the SVG edge rather than the chart area. Using the margin convention from rung 4:

If you did not use a chart area group, you write explicitly for the left axis. Either convention is fine; the margin convention from rung 4 just makes the inner group approach cleaner.

Tick control.

Three methods configure how many ticks appear and what they say., a suggestion, not a command. D3 passes the count to the scale's method, which returns "nice" values (round numbers, clean date intervals). The scale decides the final count. If you want exactly five ticks labeled 0, 25, 50, 75, 100 you use instead., overrides the scale's tick selection entirely. Useful when you have known breakpoints (a threshold, a target value, a specific date)., controls the label string. You can pass any function. The two formatters you will reach for most are:
for numbers (from the module)
for dates (from the module)

Both return a function, so you pass them directly:

The format mini language used by d3.format follows a standard specification, check the current d3 format docs for the full syntax, since specifiers are extensive., controls tick length in pixels. The inner size is how long each tick mark is; the outer size controls the two end ticks on the domain line (usually set to to suppress the extra marks at the edges). Default inner size is. Negative values point ticks inward, which is the trick behind gridlines., a convenience for the common need to suppress the end cap ticks without touching the inner size.

Gridlines: an axis with very long inner ticks.

A horizontal gridline spanning the full chart width is exactly a left axis tick with tickSize set to (negative so it points rightward into the chart). You create them by making a second axis generator from the same scale and calling it on a second group:

The resulting elements span the chart horizontally. You then style them in CSS to be subtle, light gray, dashed, low opacity, so they guide the eye without competing with the data.

This reuse pattern is important: you never maintain separate gridline data. If the scale changes (data update, resize), calling the gridlines generator again automatically regenerates the lines at the correct positions.

The domain path and tick styling.

D3 generates the domain line as a element. Many design systems want to hide it (when the chart background provides visual separation) or restyle it (thinner, different color). You can suppress it entirely:

Or target ticks specifically:

Because the tick groups have class, you can also use D3 selections after the axis call to post process specific ticks (for example, to bold a zero line or color a threshold tick differently).

The Workflow (copy this).

This procedure attaches axes and gridlines to the chart you built in rung 4. Steps reference the margin convention group setup from that lesson.

1. Confirm your scale variables are in scope.

You need xScale, yScale, chartWidth, and chartHeight (the inner dimensions after margins). These came from rung 4.

2. Create the SVG and inner chart area group (rung 4 pattern).

All axis and data elements go inside g.

3. Draw gridlines first (so they sit behind data).

4. Attach the left (y) axis.

No transform is needed here because g is already at and the left axis renders at of the group.

5. Attach the bottom (x) axis.

The transform pushes it to the bottom of the chart area.

6. Add axis labels (optional but important for standalone charts).

Axis labels ("Revenue (USD)", "Date") are plain elements, not part of the axis generator. Append them manually:

7. Style with CSS.

8. Verify the output.

Open in a browser. Check:
Left axis labels are not clipped (increase margin.left if they are).
Bottom labels are not clipped (increase margin.bottom if they are).
Gridlines reach the right edge.
No tick label overlaps another.

Produce the Artifact.

Below is a complete, self contained example. It builds on a fictional monthly revenue dataset and applies every concept from this lesson. Paste it into an HTML file and open it in a browser.

When you open this file you should see:
A bar chart with twelve monthly bars in steelblue.
A left axis with dollar formatted labels  and no outer tick caps.
Horizontal dashed gridlines aligned with the y axis ticks, sitting behind the bars.
A bottom axis showing abbreviated month names.
Axis labels identifying both dimensions.

Pitfalls.

Pitfall 1: Calling the axis directly instead of through.

Wrong:

Right:

passes the selection as the first argument to fn and returns the selection for further chaining. The direct invocation technically works but breaks chaining and surprises collaborators.

Pitfall 2: Forgetting the transform on the bottom axis.

Without, the bottom axis renders at, the top of the chart area, overlapping your data. Every axisBottom needs a transform to push it down. axisLeft does not need an x offset if you are already inside a margin offset group.

Pitfall 3: Axis labels clipped by the SVG.

If tick labels are cut off at the edges, the SVG viewBox or dimensions are too tight. The fix is to increase the relevant margin and recompute chartWidth / chartHeight. Never reduce font size as the first response, first check whether the margin is adequate for the expected label widths.

Rule of thumb margins:
Left axis with dollar amounts: at least 60, 70 px.
Bottom axis with rotated dates: at least 50, 60 px.
Top/right with no labels: 20, 30 px for breathing room.

Pitfall 4: Band scales and on the bottom axis.

scaleBand does not implement the protocol that continuous scales use. If you call on an axis backed by a band scale, D3 ignores it silently and shows all domain values. For a dense band scale (many categories), you must explicitly pass to reduce crowding:

Pitfall 5: Gridlines have a visible domain line.

After calling the gridlines axis, you will notice a short vertical line at, the domain path. Suppress it:

Or in D3:

Either works; the CSS approach is more maintainable.

Pitfall 6: Overlapping x axis labels.

When the x domain has many values and labels are long, they collide. Two solutions:

Rotate labels, apply a transform after the axis call:

Truncate labels, pass a formatting function that shortens strings:

Pitfall 7: Re calling an axis appends duplicate elements.

When you update data and call the axis generator again on the same group, D3 performs a data join internally and updates existing tick elements rather than appending new ones. This is safe and correct. What is not safe is appending a brand new for every update. Append axis groups once at setup; call again on the same stored selection for updates.

Pitfall 8: Using as if it returns exact count.

is a hint. D3 will choose the nearest "clean" tick count that produces round numbers. If you need the exact tick count and exact values, use. If you need the exact count but want the values auto generated, you can ask the scale: returns an array you can inspect and then pass to.

Terms Used.

Axis generator
A function returned by, etc. When called on a selection via, it stamps, and elements representing the axis into the selected group.

A D3 selection method that invokes fn with the selection as its first argument, then returns the selection unchanged. Used to trigger side effectful generators (axes, brushes, zooms) while preserving the method chain.

Domain path
The element an axis generator appends. It draws the long baseline of the axis (the horizontal line for a bottom axis, vertical for a left axis). Often suppressed via CSS for minimalist charts.

Tick
A small perpendicular mark on an axis, accompanied by a label, that indicates a specific data value. Each tick is wrapped in a group containing a and a.

An axis configuration method that passes a suggested tick count to the underlying scale. The scale chooses the nearest clean interval; the count is not guaranteed.

An axis configuration method that explicitly sets the positions and labels of ticks, bypassing the scale's tick generation algorithm entirely.

An axis configuration method that controls how tick values are converted to label strings. Accepts any function.

d3.format(specifier)
A function factory from the module that returns a number formatting function. The specifier is a compact string like (dollar, comma separated, two decimal places).

d3.timeFormat(specifier)
A function factory from the module that returns a date formatting function. The specifier uses strftime style tokens like for "Jun 2025".

Sets the length of tick marks in pixels. Negative values extend in the opposite direction of the labels, the mechanism behind gridlines.

Sets the length of the two outer tick marks (at the start and end of the domain). Commonly set to to suppress them.

Gridlines
Horizontal or vertical reference lines drawn across the chart area. In D3 they are produced by an axis generator with a large negative tickSize and an empty tickFormat, so the tick lines extend across the chart while labels are suppressed.

Margin convention
The pattern (established in rung 4) of computing inner chart dimensions by subtracting margins from total SVG dimensions, then placing all chart content in a offset by. Axes slot naturally into this coordinate system.

A scale method (not an axis method) that expands the scale domain to round values. Call it on the scale before passing the scale to an axis to ensure the axis range starts and ends at clean numbers.

Going Deeper.

Formatting specifics. The mini language is rich: SI prefixes ( turns into ), percentages, padding, alignment. Read the format specification in the current d3 format README; the full syntax is too large for this lesson.

Time formatting and parsing. has a companion d3.timeParse for parsing strings into Date objects. When your data arrives as ISO strings you will use timeParse on the way in and timeFormat on the way out to axes.

Conditional tick styling. After calling an axis, the tick groups are selectable. You can highlight a threshold:

This pattern, call the axis, then post process selected ticks, is the idiomatic way to emphasize specific values without forking the generator.

Responsive axes. When the chart resizes, you update the scale ranges and call the axis generators again on their stored selections. Rung 10 covers the full responsive component pattern, but the axis redraw mechanism is already in place from what you learned here.

Next rung, Shape generators. You now have a chart with a proper reference frame. Rung 6 fills that frame with path based geometries: line charts, area charts, and pies. The key concept is the accessor pattern, generators that are configured with functions describing how to pull x, y, and value fields from your data objects, which mirrors the scale accessor pattern you just practiced with tickFormat.

Lesson L05 of 10, D3.js: Data Driven Documents


Part 10. Shapes And Generators Line Area Arc.

Shape Generators: Line, Area, Arc, and Pie.
Generators, not geometry: D3 hands you a function that turns your data into an SVG path string, you never write the d attribute yourself.

Tier: Intermediate Lesson handle: Build a line+area chart over a time scale using accessor functions and a chosen curve, handling missing data with, then build a donut chart with d3.pie feeding d3.arc to prove the same generator pattern works radially.

Intuition.

Imagine you work at a design agency and a client hands you a spreadsheet of monthly revenue numbers. You need to draw a line chart. The naive approach: calculate the x pixel for month 1, then month 2, compose by hand for every row, and paste it into a element. That is tedious, fragile, and completely divorced from your data.

D3's shape generators are the opposite of that. A generator is a factory built function that already knows how to transform rows of data into that string. You tell it two things, "which field in each row is the x value?" and "which field is the y value?", and then you hand it your array. It hands you back the finished path string. You set it and forget it.

The analogy that clicks for most people: a generator is like a pasta machine. You configure the machine once (dial in the thickness, choose the shape attachment). Then you feed raw dough through one end and get consistent, perfectly formed pasta out the other. You never touch the internal gears. The "dough" is your data array; the "pasta" is an SVG path string.

This pattern, configure a generator with accessors, call it with data, is shared across every shape in D3: d3.line, d3.area, d3.arc, d3.pie, d3.stack, and even the symbol generators used in scatter plots. Learn it once and you know them all.

What's Actually Happening.

SVG Paths in One Paragraph.

An SVG element has a single d attribute that encodes a sequence of pen commands. lifts the pen and moves to a point. draws a straight line. draws a cubic Bézier. Z closes the shape back to the start. A full path string for a simple triangle looks like. Browsers parse that string and render the shape. SVG path math is not mysterious, it is just a compact notation for sequences of pen strokes.

D3 generators produce exactly these strings. They abstract the coordinate arithmetic so you describe your data, not your pixels.

The Generator as a Configured Function.

When you write:

you are calling which returns a function. You then chain accessor methods onto it. and each accept a function that receives one datum and returns a pixel coordinate. The generator stores those accessors internally.

Later, when you write:

you are invoking that configured function with your data array. Internally, D3 iterates over every item in data, calls your accessor for each one, calls your accessor for each one, and accumulates the path command string. The string it returns goes straight into the d attribute.

This is the pattern you must internalize: configure once, call with data.

Curve Interpolators.

A line generator connects points. But how it connects them, sharp corners, smooth Béziers, staircase steps, is controlled by a curve interpolator. You set it with:

The most common choices and what they communicate:

The curve choice is an editorial decision. curveBasis makes a noisy dataset look cleaner but implies smoothness that may not exist. curveLinear is the most honest. Choose based on what story the data tells and how much you want to interpret it visually.

d3.area, Filling Below the Line.

d3.area is d3.line with a floor. You give it a baseline (usually, the bottom of the chart area) and a ceiling (the data value), and it draws a filled polygon. The shape looks like a line chart with the region between the line and the x axis shaded.

is the bottom edge accessor; is the top edge. Both accept functions (or constants). For a chart where the floor is always the bottom of the plotting area, is a constant, no function needed.

Handling Missing Data with.

Real datasets have holes. A sensor goes offline. A data point was not collected. You want the line to lift its pen and resume rather than drawing a diagonal line through zero.

Both d3.line and d3.area have a method that accepts a predicate function:

For each datum, if returns false, the generator emits a M (move) command at the next valid point rather than an L (line) command, creating a visible gap. The path is still one element; the gaps are encoded in the d string itself.

d3.arc, The Radial Generator.

An arc generator produces the d string for a wedge or ring segment. Its mental model is a slice of a pie or donut:

The arc generator expects angles in radians, measured clockwise from 12 o'clock (angle 0 points up, like a compass). This is D3's radial convention and differs from standard math angles (counterclockwise from 3 o'clock).

You almost never compute startAngle and endAngle by hand. That is what d3.pie is for.

d3.pie, The Layout, Not the Renderer.

d3.pie is a layout function, not a shape generator. It does not emit SVG. It takes an array of raw values and returns an array of arc descriptor objects, each containing startAngle, endAngle, value, index, and a reference to the original datum.

You then feed each arc descriptor into to produce the path string. The two step split is intentional: d3.pie handles the math (proportion becomes angle), and d3.arc handles the geometry (angle becomes path string).

d3.stack, A Quick Note.

d3.stack follows the same pattern for stacked area charts. It takes an array of objects (each representing one time point) and a list of keys (each representing one series), and returns a stacked array where each series has been offset by the sum of the series below it. You feed the output into d3.area per series. This lesson does not build a full stacked chart, but the pattern is identical, configure a layout function, call it with data, draw with a generator.

The Workflow (Copy This).

Part A, Line + Area Chart.

Step 1: Set up the SVG with the margin convention

Step 2: Parse your data

Always parse dates when they arrive, do not leave them as strings.

Step 3: Build scales (recap from L04)

Step 4: Add axes (recap from L05)

Step 5: Configure the area generator

Step 6: Configure the line generator

Reuse the same accessors, the line sits on top of the area:

Step 7: Append the area path, then the line path

Draw the area first (it goes behind the line):

Notice: binds the whole array to one element (not ). The generator receives the array in one call. This is the correct pattern for generators, see the Pitfalls section for why.

Step 8: Verify gaps render correctly

With, the March data point should produce a visible gap in both the line and the shaded area.

Part B, Donut Chart.

Step 1: Set up a centered SVG

Step 2: Your data

Step 3: Configure d3.pie

Step 4: Configure d3.arc

You can also define a slightly expanded arc for hover states:

Step 5: Color scale

Step 6: Draw one path per arc descriptor

Note: d.data gives you back your original datum (the object) from inside the arc descriptor.

Step 7: Add centroid labels

returns the midpoint of an arc, perfect for positioning labels:

Produce the Artifact.

Below is a self contained HTML file you can open in any browser. It contains both charts side by side.

Save as and open it. You should see:
A line chart with a shaded area and a visible gap at March.
A donut chart split into four labeled segments.

Experiment: change d3.curveCatmullRom to d3.curveStep and reload. Notice how the story the chart tells changes immediately without touching the data or the SVG structure. That is the power of separating the generator from the data.

Pitfalls.

vs with generators.

Mistake: using to bind to a path element.

This does nothing useful: is for joining an array to multiple elements. A generator needs the entire array in one call.

Fix: use to bind the whole array to one element.

binds a single value (here, the array itself) to one element, so when D3 evaluates, it calls, passing the full array to the generator.

Forgetting on the area too.

Mistake: adding to the line but not the area. The line gaps, but the area still draws a filled polygon that dips to the baseline through missing points.

Fix: always set on both generators with the same predicate, or extract the predicate into a named function and share it.

Curve choice that misrepresents the data.

Mistake: using d3.curveBasis on financial data because it looks smooth. B spline curves do not pass through the data points, they treat them as control points. Your line will visually miss the actual values.

Fix: use d3.curveMonotoneX or d3.curveCatmullRom when you need smoothness and accuracy. Use d3.curveLinear when in doubt. Reserve d3.curveBasis for decorative or approximate contexts.

d.data vs d in a pie/arc context.

Mistake: trying to access d.label on an arc descriptor.

Fix: remember that d3.pie wraps your original datum. Use d.data to reach it:

innerRadius / outerRadius as functions vs constants.

Mistake: always passing a constant for outerRadius, then wondering why individual slices can't be grown on hover.

Fix: both innerRadius and outerRadius accept accessor functions that receive the arc descriptor, just like and on a line. For hover effects, keep two arc generators (normal and expanded) and swap between them via transition, or pass a function that reads a flag:

Not calling on the y scale.

Mistake: the y domain ends exactly at the max data value, so the top data point lives on the chart border with no breathing room.

Fix: always call on linear scales used for axes. It rounds the domain outward to a human friendly number. This was covered in L04 but it is easy to forget when you are focused on generators.

Drawing the line before the area.

Mistake: appending the line path before the area path. Because SVG renders in document order, the area (which comes second) paints over the line.

Fix: append the area first, then the line. The line will sit on top of the shaded region as intended.

Terms Used.

Shape generator
A D3 function that consumes a data array and returns an SVG path string. Examples. You configure it with accessor methods, then call it with data.

Accessor function
A callback you pass to a generator method (, ) that receives one datum and returns the relevant value. The generator calls this for every item in the array.

d attribute
The attribute on an SVG element that contains the sequence of pen commands (M, L, C, Z, etc.) that define the shape. Shape generators produce the string that goes here.

Curve interpolator
A strategy object passed to that determines how a line or area connects its data points. Examples: d3.curveLinear, d3.curveCatmullRom, d3.curveStep.

A method on d3.line and d3.area that accepts a predicate function. When the predicate returns false for a datum, the generator lifts its pen (emits a move rather than a line), creating a visible gap.

A generator like d3.line but with two y accessors: (the baseline) and (the data value). Produces a filled polygon between the two.

A generator that produces the d string for a wedge or ring segment. Accepts innerRadius, outerRadius, startAngle, and endAngle. Angles are in radians, measured clockwise from 12 o'clock.

A layout function (not a renderer) that converts an array of values into arc descriptor objects with startAngle, endAngle, value, and data fields. Its output feeds directly into.

Arc descriptor
One object in the array returned by. Contains startAngle, endAngle, value, index, and data (your original datum). The generator accepts these directly.

A method on a configured d3.arc generator that returns the midpoint of a given arc descriptor. Used to position labels inside slices.

Binds a single value to a selection of one element without creating a data join. Used with generators because the generator needs the whole data array passed to it as a unit, not one element at a time.

A layout function that offsets multiple series so they stack on top of each other. Its output feeds into called once per series.

d3.schemeTableau10
A built in D3 array of ten perceptually distinct colors. Useful as the range of an ordinal scale when you need categorical colors quickly.

Going Deeper.

Experiment with every curve interpolator. Build a simple chart with a dropdown that swaps the value and redraws. You will immediately feel when each one is and is not appropriate, which is more valuable than any table of descriptions.

Try d3.stack. Take the donut data from Part B, add a month dimension so you have multiple months of the same four categories, and use d3.stack with d3.area to produce a stacked area chart. You will see the same accessor pattern, now applied per series in a loop.

Explore d3.symbol. Scatter plots need point markers. is a generator that produces the d string for circles, crosses, diamonds, triangles, and more. It follows the same configure then call pattern.

Read the D3 source for d3.line. It is under in the d3 shape repository on GitHub. The loop is about thirty lines. Seeing exactly how it calls your accessor function and builds the string will demystify every generator permanently.

Next rung (L07, Transitions): Everything you drew in this lesson is static. Transitions will let you animate a redraw, changing the d attribute of a path with a tween rather than a jump. The line generator becomes essential there: you will call it again with new data and let D3 interpolate the path string in between. The generator you built here is exactly the function you will hand to a transition's. That is what L07 covers.


Part 11. Transitions And Animated State.

Transitions: Animating Between States.
Motion as meaning: Transitions turn a static redraw into a readable animation that preserves the viewer's sense of object identity.

Tier: Advanced Lesson handle: Make the rung 3 data join animate: entering bars grow from the baseline, updating bars ease to new positions, exiting bars shrink and fade, with a staggered delay, and gate the motion behind a check.

Intuition.

Imagine you are watching a bar chart on a dashboard. The data refreshes. If the bars just snap to their new heights instantaneously, you have to do real cognitive work to figure out what changed: you need to compare what you remember with what you now see, bar by bar, color by color. Your working memory is doing the job that the visualization should be doing.

Now imagine the bars slide smoothly to their new heights. Bars that grow tell you "this went up." Bars that shrink tell you "this went down." A bar that slides sideways tells you the category moved. You do not have to remember the before state, you watch the transition and the information transfers directly.

This is not decoration. It is what perceptual psychologists call object permanence applied to graphics. The viewer's visual system tracks objects through time, so if a circle labeled "Product A" smoothly moves and resizes rather than disappearing and reappearing, the viewer correctly concludes that Product A changed, rather than concluding that Product A vanished and something new arrived.

D3 transitions are built on exactly this insight. They do not add animation on top of a finished chart. They are first class citizens of the data join you already know. Entering elements announce their arrival. Updating elements communicate their change. Exiting elements signal their departure. The transition system ensures those three acts happen simultaneously, smoothly, and interruptibly.

The concrete analogy: think of a theatrical stage change in full view of the audience. Props slide in from the wings, existing pieces rearrange themselves, old pieces slide off. The audience never loses the thread. That is what does to your DOM.

What's Actually Happening.

The transition object.

When you call on a selection, D3 creates a transition object, a lightweight wrapper around the same set of DOM nodes, but with a different internal pipeline. Instead of setting attributes immediately, calls like and register tweens: functions that will be called once per animation frame with a normalized progress value t that runs from to.

D3's scheduler (built on requestAnimationFrame) advances all active transitions on each frame, evaluates their easing functions to turn elapsed time into a progress value, and calls every registered tween. The tween computes the interpolated value and writes it directly to the DOM node. This is why transitions are efficient: there is one rAF loop, not one timer per element.

Easing functions.

The easing function is what turns raw elapsed time, a linear ramp from 0 to 1, into a progress value that may accelerate, decelerate, overshoot, or bounce. D3 ships a large library of easing functions under. The default is d3.easeCubicInOut, which is a gentle S curve: it starts slow, accelerates through the middle, then decelerates into the final position. This mimics the physics of real objects and feels natural to human perception. You can replace it with or any function that maps to (or slightly beyond, for overshoot effects).

Interpolators.

D3 knows how to interpolate numbers, colors, SVG transforms, and even SVG path strings. When you call, D3 inspects the current value, the target value, and picks the right interpolator automatically. For colors it interpolates in Lab color space (perceptually uniform) by default if you use d3.interpolateHcl explicitly, but the automatic interpolator for color strings interpolates in RGB, be aware of this if you care about color quality. For d path strings, D3 will do basic string interpolation, which works only if the two paths have the same number of commands; otherwise you need a custom tween or a flattening technique (covered in Going Deeper).

Named transitions and interruption.

Every transition belongs to a name. If you create a second transition on the same element with the same name, it interrupts the first one. The element instantly jumps to wherever the interrupted transition left it, and the new transition starts from that mid animation state. This is correct behavior, not a bug, because it lets you handle rapid user interactions (e.g., a slider the user drags quickly) without queuing up a backlog of animations that play after the user has stopped caring.

You can give transitions explicit names. Named transitions only interrupt transitions of the same name, so you can run truly simultaneous transitions on the same element as long as they touch different attributes and carry different names.

The transition scheduler.

duration sets how long the transition runs in milliseconds. delay sets how long D3 waits before starting it. Both can be a constant or a function of, and that index based function is the key to staggering.

The key execution order to commit to memory:
Selection, bind data, compute enter/update/exit.
or manual enter/update/exit handling, add/remove DOM nodes synchronously.
on each sub selection, register tweens that will run asynchronously.
rAF loop fires, tweens execute every frame until is exhausted.
event fires on each element when its transition completes.

Steps 1, 3 are synchronous JavaScript. Steps 4, 5 are asynchronous, driven by the browser's paint loop.

Data binds synchronously; the tweens it registers run asynchronously on the browser's frame loop until each element's transition ends.

The Workflow (copy this).

Follow these steps in order every time you add transitions to a data join.

1. Audit your data join first.
Transitions do not fix a broken join; they expose it. Make sure your join is working correctly without animation before you add. Entering, updating, and exiting elements must each contain exactly what you expect.

2. Capture the transition once; pass it in or share the settings.
Define your duration and ease in one place so all three join phases are synchronized:

Passing t to sub selections  ensures they all share the same timeline. If you call independently on enter, update, and exit, small floating point differences can cause them to desynchronize.

3. Handle enter, update, and exit explicitly, do not collapse them into 's implicit merge when you need different animations.

4. Set the enter elements' initial (pre animation) state synchronously, before the transition.

5. Merge enter and update, then apply the transition to the combined selection.

6. Animate the exit selection separately.

7. Gate all transitions behind.

Setting duration to does not skip the transition, it completes it instantly in the next frame, which is actually correct: it still fires the event and processes calls. Do not conditionally omit entirely if subsequent code depends on transition events.

8. Listen for if you need to chain behavior.

Note: on a transition fires once per element, not once for the whole selection. If you need to know when the last element finishes, see Going Deeper for the pattern using which returns a Promise.

Produce the Artifact.

Below is a complete, self contained example. It builds on the bar chart from rung 3 (the data join lesson) and rung 4 (scales). Copy it into a single HTML file and open it in a browser.

Walk through what this does:
The key function on the data join is what gives D3 the information to distinguish entering, updating, and exiting bars. "Jan" in dataset 0 is the same bar as "Jan" in dataset 2, D3 slides it to its new position rather than destroying it and creating a new one.
The exit transition collapses bars to the baseline before. If you called without a transition the bars would vanish instantly.
The enter initial state places bars at (the baseline) with. This is the "from" state of the animation. Without it, entering bars would pop in at full height from wherever the attribute was last set (which would be undefined, defaulting to 0 in y, the top of the chart).
The stagger delay means bars animate in sequence from left to right rather than all at once. This directs the viewer's eye and helps them distinguish individual data points.
The shared transition object t ensures exits, updates, and enters all synchronize to the same 600ms window. If a bar is updating (already existed) and you stagger it 200ms, it starts at the 200ms mark of the overall 600ms transition.
The axes animate for free: causes the tick labels to fade in/out and positions to interpolate just like the bars.
Text is not interpolatable as a continuous value, you cannot smoothly animate a number label from "42" to "61" character by character in a meaningful way. The code sets directly inside the transition, which causes it to switch at the start of the transition. If you want animated counter text, you need a custom tween (see Going Deeper).

Pitfalls.

Pitfall 1: Forgetting to set the enter element's initial state.

Symptom: New bars appear to grow from the top of the chart downward, or fly in from.

Cause: You called on entering elements without first setting their starting y and height. D3 interpolates from the element's current attribute values. If they were never set, those attributes default to browser defaults, usually, which can be anywhere depending on the SVG coordinate system.

Fix: Always set the complete initial state synchronously on the enter selection before calling.

Pitfall 2: Calling without a transition on exit elements.

Symptom: Exiting bars vanish instantly while entering and updating bars animate smoothly. This looks jarring and confusing, bars disappear mid animation.

Fix: Chain before. D3 will wait for the transition to complete, then remove the node.

Pitfall 3: Not using a key function on.

Symptom: Updating bars jump to wrong positions. A bar labeled "Apr" might animate into the position where "Jan" ended up. Or, bars that should update instead exit and re enter at random.

Cause: Without a key function, D3 matches by index. If the new dataset has a different length or order, the index correspondence is wrong.

Fix: Always pass a key function when your dataset can change order or length.

Pitfall 4: Creating a new transition object for each sub selection.

Symptom: Enter, update, and exit animations desynchronize, exits finish while enters are still starting, or bars flicker because update completes before exit.

Cause: Each call creates an independent timeline anchored to the moment it was created. Sub millisecond differences in JS execution time become visible as desync.

Fix: Create one shared transition and pass it to all three sub selections.

Pitfall 5: Animating text content with inside a transition.

Symptom: The label reads "42" through the entire animation and then snaps to "61" at the end, or, if is called before, it snaps at the beginning. Either way, no smooth counter effect.

Cause: SVG/HTML text content cannot be interpolated the same way numeric attributes can. inside a transition sets the text content immediately at the transition start (or at some frame if using a tween), not at completion.

Fix for "snap at start": Call inside a call that fires at, or just accept the snap and design around it. If you want a counting animation, use a tween:

Pitfall 6: Ignoring interruption, transitions pile up on rapid interaction.

Symptom: User clicks "Next dataset" three times quickly. The chart animates through two intermediate states before reaching the final one, even though the user is already looking at a completely different view. The animation lags behind reality.

Cause: Each click schedules a new transition. If the previous one has not finished, two transitions coexist on the same element (if they have different names) or the older one is interrupted (if same name).

Fix: D3 interrupts same named transitions automatically, this is correct behavior. Make sure all your transitions share the same name (or use the default unnamed transition) so a rapid second click interrupts the first. You do not need to debounce clicks; you need to not use different named transitions for sequential updates.

Pitfall 7: Forgetting.

Symptom: A user with vestibular disorders or motion sensitivity experiences nausea or discomfort from your chart. You fail a basic accessibility audit.

Fix: Check the media query and set duration to for those users. This is not optional for production work.

Consider also listening for changes at runtime, a user may toggle this system preference while your page is open:

Pitfall 8: Animating d path attributes across differently structured paths.

Symptom: A line or area morphs through visually broken intermediate shapes, spikes, collapses, or knots, when the number of data points changes between updates.

Cause: D3's default string interpolator for the d attribute works character by character. If the two path strings have different numbers of SVG commands, the interpolation is meaningless geometrically.

Fix: Keep path element counts stable by filtering or padding data, or use a dedicated path interpolation library such as flubber. For bar charts (rects), this pitfall does not apply, each bar is a separate element. It only bites you with single path line/area charts. This is covered more in Going Deeper.

Terms Used.

Transition object
The return value of on a selection. It references the same DOM nodes but queues tweens instead of setting values immediately.

Tween
A function registered on a transition that is called on every animation frame with a normalized progress value. It computes and writes the intermediate value for one attribute or style on one element.

Easing function
A function that maps linear time progress to a potentially non linear output used as the t argument to tweens. Examples: d3.easeCubicInOut, d3.easeBounceOut, d3.easeLinear. Controls the "feel" of the motion.

Interpolator
A function that takes a t value and returns a blended value between a start and end. D3 selects interpolators automatically for numbers, colors, and transforms; you can provide custom ones via or.

Duration
The length of time (milliseconds) a transition runs, set via. Can be a constant or a function of.

Delay
The time (milliseconds) D3 waits before starting a transition, set via or for staggering. Delay and duration are independent: a 100ms delay plus 600ms duration means the element finishes at 700ms.

Stagger
A pattern where delay is a function of index, causing elements to animate in sequence rather than all at once. Directs the viewer's eye and helps distinguish individual elements.

Interruption
When a second transition starts on an element that already has an active transition of the same name, the first transition is canceled at its current interpolated state and the second one begins from there. This is D3's default behavior and is intentional.

Named transition
A transition created with. Named transitions only interrupt other transitions of the same name, allowing truly concurrent animations of different attributes on the same element.

event
A transition event that fires on each element when that element's transition completes. Registered with. Note: it fires per element, not once for the whole selection.

Returns a Promise that resolves when all elements in the transition have completed. The modern way to chain behavior after a complete transition without manually counting events.

A CSS media feature  that reflects the user's operating system preference for reduced motion. Accessible charts respect this by setting animation duration to when it is set.

Key function
The second argument to: a function that tells D3 how to match incoming data to existing DOM elements. Essential for correct enter/update/exit computation when data order or length changes.

Going Deeper., the modern Promise based approach.

Instead of counting events manually, returns a Promise that resolves when every element in the selection has completed its transition. This makes it easy to chain sequential animations:

Custom tweens for path morphing.

When the d attribute path string changes in shape (different numbers of commands), automatic interpolation produces garbage. The library flubber provides shape aware morphing, it decomposes polygons and matches vertices before interpolating. Integrate it as a custom tween:

Animating axis tick labels individually.

D3's built in axis transition animates the entire axis group. If you want fine grained control, fading in new tick labels while fading out old ones, you can render ticks manually using the scale's and methods, then apply your own data join to elements. This is advanced but worth understanding for polished charts.

d3.interpolateHcl vs. default color interpolation.

Default color interpolation for fill and stroke goes through RGB space, which can produce desaturated muddy colors in the middle of the transition (e.g., blue to red passes through a gray). Use d3.interpolateHcl explicitly for perceptually uniform color transitions:

Coordinating transitions across multiple chart elements.

When a chart has bars, a line overlay, and axis labels that all need to animate together, the shared transition object pattern  is the cleanest solution. For more complex orchestration, staggered phases, second order animations, consider relative to the shared timeline, or use to chain phases.

The canvas fallback.

Transitions are fundamentally tied to the DOM. Once you have thousands of animated elements, rAF + tween overhead on DOM nodes becomes the bottleneck. At that scale, you would move rendering to a element and write your own animation loop using d3.timer, D3's lower level scheduler that does not require DOM elements. This is covered in rung 9 (Layouts and the SVG/Canvas Decision).

What rung 8 builds on this.

Rung 8 (Interaction: Events, Tooltips, Zoom, and Brushing) will teach you to fire transitions in response to user gestures. The pattern you learned here, capture a shared t, apply it to enter/update/exit, is exactly what you will call inside a handler or a callback. The visual feedback of a smooth zoom or a brushed highlight depends on the same transition mechanics you now control.


Part 12. Interaction Events Tooltips And Brushing.

Interaction: Events, Tooltips, Zoom, and Brushing.
Visualization becomes a tool: D3's event model, pointer tracking, bisector based crosshairs, brush range selection, and zoom transform turn a static chart into something the user can explore.

Tier: Advanced Lesson handle: Add a moving crosshair tooltip to the rung 6 line chart using a bisector to find the nearest datum, then drop a d3.brush on it so dragging a region emits a selected domain you could use to filter a second linked chart.

Intuition.

Picture a flight tracking website. The map is beautiful but inert until you hover over a route and a callout card tells you the airline, gate, and delay. Click and drag a region of the map and the sidebar list filters to only those flights. That is interaction in its purest form: the pointer becomes a query, the selection becomes a filter, and two previously independent panels become a coordinated view.

D3 achieves the same thing with three collaborating ideas:
Event listeners on SVG elements, the same browser event system you already know (click, mousemove, pointerenter) but accessed through D3's method, which automatically binds the datum living on that element to the handler.
Pointer position math, the helper converts raw browser coordinates to the coordinate space of your SVG, and a bisector function does a binary search on your data array to find the nearest datum along the x axis in O(log n) time.
Gesture recognizers, wraps the drag select gesture into a reusable behavior, just as wraps pan and pinch to zoom. You attach them to a group, listen for their events, and receive back a selection or transform that you apply to whatever other chart you like.

Think of these three pieces as: listen becomes locate becomes respond. The listener fires on user gesture. The locator maps pixels back to data. The responder updates DOM, whether that is moving a crosshair line, showing a tooltip card, or re scaling a linked chart.

What's Actually Happening.

The method and datum binding.

When you write:

D3 calls addEventListener on every node in the selection. The handler signature is where d is the datum bound to that particular node via the data join you learned in rung 3. That binding is stored on the node itself as node. data; D3 just unpacks it for you. This is why you do not need a separate lookup table, the data travels with the element.

For elements that are not part of a data join (like an invisible overlay rectangle you draw purely to catch mouse events), d is undefined and you rely on d3.pointer to locate where in data space the cursor sits.

The browser's event.clientX / event.clientY are in viewport pixels. SVG has its own local coordinate system, potentially translated, scaled, or embedded inside a scrollable page. subtracts the container's bounding box and accounts for any SVG transform currently applied, returning in SVG user units. Always use this rather than event.offsetX, offsetX misbehaves on nested elements and across browsers.

Bisector: binary search on sorted data.

Given a sorted array of dates, returns a function that accepts and binary searches for the insertion point. You compare the neighbors at and index to find which datum is closer to the cursor's x value. This is O(log n), fine for any real dataset.

xScale.invert is the reverse of the scale you built in rung 4, it maps pixels back to a domain value, which is why scales earn their keep: they are two way.

The invisible overlay.

You rarely attach mousemove directly to the line path. A path's hit region is only the stroke itself, move the cursor one pixel to the side and the event stops firing. The fix is an invisible covering the full plot area, placed last in the SVG so it sits on top, with and. All mouse events land on this rect; your handler then does the bisector math to find the nearest point.

is a behavior: you call it on a element and it installs drag listeners that paint the familiar translucent selection rectangle. On every drag event it emits a brush event (and start / end variants) whose event.selection is in pixel coordinates. Map those back through xScale.invert and you have a date range, the domain selection, ready to pass to a second chart.

D3 adds and handle rectangles to the group automatically; you can style them with CSS.

works the same way, attach it to an element, listen for zoom events, and receive event.transform, a d3.ZoomTransform object with, and (scale factor). The canonical pattern for semantic zoom (where axes and data points reposition rather than the whole SVG stretching) is.

returns a new scale, it does not mutate the original, so your brush (which still uses xScale) is unaffected.

Coordinated views.

A coordinated view is nothing more than two charts sharing a piece of state. That state might be a domain array, a Set of selected IDs, or a reactive store. The brush handler updates the state; the second chart's redraw function reads it. No framework required, a plain module level variable and a redraw call suffice for a single page example.

Pointer events and hit targets.

on elements that should not block mouse input (e.g., the crosshair lines themselves). on invisible overlay rects that must catch events despite having. Getting this wrong is the most common cause of "my mousemove stops firing when the cursor crosses the path."

The Workflow (copy this).
Start from the rung 6 line chart, you need an SVG with margin convention, an xScale (time), a yScale (linear), a line generator, and a for the series.
Add an overlay rect, append a after the path, same width/height as the plot. This is your event catcher.
Build the bisector. Write a helper that inverts the scale, bisects, and returns the closest datum.
Add crosshair elements, two elements (vertical and horizontal) and a snapped to the current point, plus a tooltip group containing a background and elements for label and value. Set all to initially.
Wire mousemove on the overlay rect, call d3.pointer, find the nearest datum, position the crosshair elements, fill the tooltip text, and set everything to.
Wire mouseleave, hide the crosshair group.
Add a brush group, append before the overlay rect (so brush handles still receive pointer events). Create with extent and call it on the group.
Handle the brush event, map event.selection through xScale.invert to get a date range. Log it first, then pass it to whatever linked view you want to update.
Style, CSS for fill and stroke, crosshair stroke dasharray, tooltip card background.
Test edge cases, drag to the very left edge (bisector returns index 0), hover beyond the last date, rapid mouse movement.

Produce the Artifact.

Below is a complete, self contained example. It builds on the rung 6 line chart and adds a crosshair tooltip plus a brush whose selection is logged. Adapt the data array and accessor names to your own dataset.

What each section demonstrates.

Pitfalls.
Attaching mousemove directly to the.

Symptom: The tooltip appears only when the cursor grazes the line stroke, vanishes the moment the cursor moves a few pixels away.

Fix: Add an invisible overlay covering the full plot area (see step 2 in the workflow). The path's hit area is only its stroke; the rect covers the entire plot.
Using event.offsetX instead of d3.pointer.

Symptom: Tooltip snaps to wrong positions when the page is scrolled, when the SVG is embedded inside a transformed element, or when nested SVG elements fire the event.

Fix: Always use. Pass the that has the margin transform as the reference node, not the, otherwise you have to subtract the margins yourself.
The brush blocks the tooltip.

Symptom: Once a brush selection exists, mousemove on the overlay stops firing because the brush's internal sits on top.

Fix: Understand the DOM stacking order. D3's brush installs its own overlay rect. You need to either (a) place your mouse catcher inside the brush group so brush events propagate out, or (b) re raise your overlay rect after calling. The example above uses for clarity. In production, using on the brush's selection rectangle and listening on a sibling element is cleaner.
Bisector returns index 0 or data.length.

Symptom: Accessing throws when, or is undefined when.

Fix: Guard both neighbors:

This is shown in nearestDatum above.
Brush and zoom fighting each other.

Symptom: You attach both and to the same element. Dragging triggers both.

Fix: Attach them to different elements. A common pattern is a "focus + context" chart: the smaller context chart has the brush; the larger focus chart has the zoom. Alternatively, use keyboard modifiers to switch modes. Never attach both behaviors to the same node without explicit mode switching.
Tooltip card text overflows its background rect.

Symptom: Long date strings extend past the tooltip background.

Fix: Either size the dynamically after setting the text (measure with ), or use a fixed width format. For production, an HTML absolutely positioned over the SVG is far easier to style and avoids the text measurement problem entirely:
Forgetting on crosshair elements.

Symptom: The crosshair lines themselves catch mouse events, causing the tooltip to flicker or the mouseleave to fire prematurely when the cursor crosses a crosshair line.

Fix: Add to every decorative element (crosshair lines, snap dot, tooltip group). Only the overlay rect should receive pointer events.
Brush event.selection is null on a simple click.

Symptom: Clicking inside the chart area without dragging throws an error because event.selection is null and you try to destructure it.

Fix: Guard the callback immediately:
Linked chart does not update when brush moves.

Symptom: The brush fires correctly (logged domain looks right) but the second chart never redraws.

Fix: Trace the data flow. The most common cause is that the second chart's redraw function closes over a stale reference to the original scale. The brush produces new domain values; the second chart must call and then redraw its path, axis, and any other dependent elements. Confirm you are calling redraw inside both and events, not just.
xScale.invert is not a function.

Symptom: Runtime error when trying to convert brush pixel coordinates back to domain values.

Fix: invert only exists on continuous scales (time, linear, log, etc.). If you used scaleBand or scaleOrdinal, there is no built in inverse. For ordinal scales you need a manual lookup: find the band whose range contains the pixel.

Terms Used.

D3's method for attaching a DOM event listener to every node in a selection. The handler receives, the datum is the value bound to that node by the data join.

Converts browser viewport coordinates from a pointer event into the local coordinate space of node. Returns in SVG user units.

bisector
creates an object with and methods that binary search a sorted array for an insertion point. Used to find the nearest datum to the cursor in O(log n) time.

The reverse of a continuous scale: maps an output value (pixels) back to the input domain (e.g., a Date). Only available on continuous scales.

overlay rect
An invisible drawn over the full plot area with and, used as a single, reliable target for mouse and touch events instead of trying to catch them on narrow path strokes.

/ /
Behavior factories that install drag select gesture handlers on a element. Fire start, brush, and end events with event.selection containing pixel coordinates of the dragged extent.

event.selection
The current selection of a brush: for brushX, for 2 D brush, or null if no selection exists.

Behavior factory for pan and zoom gestures. Fires zoom events with event.transform, a d3.ZoomTransform with.

Returns a new copy of scale with its domain adjusted to reflect the current zoom transform, without mutating the original scale.

semantic zoom
Zooming strategy where data points and axes reposition/rescale to show more detail, as opposed to geometric zoom where the entire SVG image is simply scaled up.

coordinated views
Two or more charts sharing a piece of mutable state (e.g., a selected date range) so that interaction with one automatically updates the other.

CSS property that makes an element transparent to pointer (mouse/touch) events, letting them fall through to elements below.

CSS property that forces an element to receive pointer events even when it has or.

crosshair
A pair of perpendicular lines (one vertical, one horizontal) that follow the cursor and intersect at the snapped data point, giving the viewer precise x and y coordinates at a glance.

snap to nearest
The UX pattern where the tooltip and crosshair jump to the exact data point nearest the cursor rather than interpolating between points, making individual observations readable.

Going Deeper.

Event delegation at scale, When you have thousands of elements, individual mouseover listeners on each become expensive. Attach a single listener to the parent, then read event.target. data to determine which child was hit. This is the same delegation pattern used in the DOM long before D3.

HTML tooltip vs. SVG tooltip, For anything more complex than a label and a value, use an absolutely positioned. HTML lets you use CSS flexbox, borders, images, and system fonts without fighting getBBox. Position it with event.pageX / event.pageY plus a small offset. Remove or hide it on mouseleave.

Touch and pointer events, mousemove does not fire on touch screens. Use pointermove instead (it unifies mouse, touch, and stylus). For brush and zoom, D3 already handles touch events internally, but your custom overlay listeners need updating.

Focus + context pattern, A classic two panel layout: a small "context" chart at the bottom shows the full date range with a brush; a tall "focus" chart at the top shows only the brushed range in detail. The brush's end handler updates the focus chart's and redraws. This is covered in the official D3 brush examples and is the canonical way to explore time series data.

Debouncing and throttling, mousemove fires at screen refresh rate ( 60 Hz). If your update handler is expensive (redraws a large canvas, fires a network request), wrap it with requestAnimationFrame or a lodash style throttle. Brush events also fire continuously while dragging; consider using only if the linked redraw is slow.

d3 zoom + d3 brush together, Combining both requires careful thought about which element owns which gesture. The standard approach is a two chart layout: brush on the context chart, zoom on the focus chart, with each updating the other's state when it changes.

Rung 9 preview, Layouts and the SVG/Canvas decision, Once your chart becomes interactive, performance matters. A force directed graph with 5,000 nodes and drag to reposition is where the DOM stops scaling. Rung 9 introduces layout algorithms (force, tree, pack, stack) and teaches you when to abandon SVG in favor of a with a quadtree for hit detection, the same interaction logic, but a fundamentally different rendering substrate.


Part 13. Layouts Force Hierarchy Stack And Canvas.

Layouts and the SVG/Canvas Decision.
Algorithms first, pixels second: D3 layouts compute positions; you choose how to draw them, and when the DOM runs out of road, Canvas takes over.

Tier: Expert Lesson handle: Build a force directed graph that settles via a tick loop and is draggable, then re render the same node set on a Canvas with a quadtree for hit testing, and write a short note on the count at which you would switch from SVG to Canvas.

Intuition.

Think of a city planner. The planner does not build roads, they compute where roads should go, then hand blueprints to construction crews. D3 layouts are that planner. A force simulation does not draw nodes; it fills in node.x and node.y. A treemap algorithm does not paint rectangles; it fills in node.x0, node.y0, node.x1, node.y1. Once the algorithm finishes its work, you reach for the drawing primitives you already know from earlier rungs, select, attr, path generators, and place every element where the layout told you to.

That separation is liberating. The same hierarchy object can feed a tree, a cluster, a partition, a treemap, or a pack, switching layouts is usually a one line change because the drawing code is already written.

The second half of this lesson adds a harder question: when do you stop using SVG at all? SVG is a retained mode system. Every you put on screen is a live DOM node that the browser tracks, styles, hit tests, and repaints. That machinery is wonderful at a few dozen nodes, acceptable at a few hundred, and catastrophic at tens of thousands. Canvas is an immediate mode surface: you paint pixels, the browser forgets everything, and no DOM overhead accumulates. The price you pay is that Canvas has no built in hit testing, which is where D3's quadtree earns its place.

What's Actually Happening.

The layout families.

Force simulation

A force simulation is a physics engine running inside your JavaScript thread. It maintains an array of node objects and an optional array of link objects, then applies a collection of forces at each time step. Forces are just functions that nudge node velocities, Barnes Hut approximation of repulsion (or attraction) between every pair of nodes. The strength parameter is negative for repulsion, positive for gravity., pulls the whole graph's centre of mass toward a point so the layout does not drift off screen., a spring that tries to hold connected nodes a target distance apart., prevents nodes from overlapping; radius can be a function of the datum.
/, soft attractor along one axis, useful for separating groups.

Each time step is called a tick. After each tick the simulation emits a event. You listen to that event and update your SVG element positions or issue a Canvas clearRect + repaint. The simulation runs "hot" (alpha near 1) and cools toward zero over roughly 300 ticks by default, after which it stops and emits. You can reheat it with whenever data changes or the user drags a node.

Hierarchy layouts

All hierarchy layouts start from a root node produced by. This root has, (if you called ), and pointers back to parents. data itself is just a plain nested object:

The five drawing layouts share that root:

You call the layout as a function: mutates the root and all descendants in place and returns the root.

Stack and streamgraph

is not in but belongs in the same "algorithm" family. It takes a dataset of rows and a list of series keys, and produces a stacked array where each series has baseline/top pairs per row. Feed that output into with and to get a stacked area or streamgraph. The offset and order options control how baselines are computed, d3.stackOffsetWiggle with d3.stackOrderInsideOut produces the classic StreamGraph that minimises visual wiggle.

The SVG/Canvas decision.

SVG is a DOM tree. Every element participates in:
style resolution (CSS cascade)
layout (even elements force the browser to check containment)
hit testing (the browser walks the tree on every mousemove)
painting (the GPU compositor must track layers)

That overhead is roughly constant per node. Empirically, and the D3 community's rule of thumb has remained stable across browser generations, SVG begins to stutter noticeably somewhere in the low thousands of nodes. The exact threshold depends on node complexity (a is cheaper than a with six children), animation, and the user's hardware. A common practical guideline is:
Under 500 nodes: use SVG freely; you get CSS, DevTools inspection, and accessibility for free.
500, 2 000 nodes: profile before deciding; static or slowly updating SVG may still be fine.
Over 2 000 simultaneously animated nodes: switch the marks layer to Canvas. Keep SVG for axes, labels, legends (low node count, high interactivity).

Verify current guidance against the D3 docs and recent browser benchmarks, these numbers shift as browsers improve.

Canvas hit testing with a quadtree.

On Canvas, a mousemove gives you pixel coordinates. You have no, no event delegation, no CSS. You need spatial lookup. D3's indexes points in O(log n) per query:

After a force tick that moves nodes, call on a freshly built tree (or remove and re add all points). Rebuilding is O(n log n) but fast enough for interactive frame rates on tens of thousands of points.

The hybrid pattern.

The cleanest large scale pattern is:
Canvas for all the data marks, circles, links, paths drawn with the 2D context.
SVG overlay (same size, ) for axes, gridlines, and annotations.

The Canvas handles the heavy lifting; the SVG retains its crisp text, its CSS theming, and its accessibility attributes without incurring per datum DOM cost.

The Workflow (copy this).

Part A, Force directed graph on SVG.
Install modules

Or import the full bundle:
Prepare data, nodes array (objects with at least an id) and links array (objects with source and target referencing node ids or indices).
Create the simulation
Draw links and nodes, append SVG elements for links and (or ) for nodes.
Wire the tick handler
Add drag, drag fixes a node in place while the user holds it, then releases it:

Dragging pins a node with fx/fy and keeps the simulation hot, releasing must reset alphaTarget or the layout never cools.
Update on data change, call, update link force data, bump alpha, restart.

Part B, Same data on Canvas with a quadtree.
Add a element the same size as the SVG container. Set and scale the context: for crisp rendering on HiDPI screens.
Reuse the same simulation, the physics does not care about the renderer.
Replace the tick handler with a Canvas repaint:

Note: batching all links into a single path before is dramatically faster than one per link.
Build and query the quadtree on mousemove:
Highlight hovered node, store hoveredNode, redraw in the tick handler or on demand.

Part C, Write the threshold note.

At the bottom of your file (or as a code comment), write:
"Switch to Canvas when the count of simultaneously animated SVG elements exceeds roughly 1 000, 2 000 in modern browsers, or when profiling shows rendering or painting dominating frame time. Verify this against current browser benchmarks, the threshold rises as browser engines improve. For this project's dataset of N nodes: your assessment."

Produce the Artifact.

Below is a complete, runnable example. Copy it into an HTML file and open it in a browser. The first panel is SVG; the second is Canvas. They share one simulation.

What you should see: two side by side panels running the same physics. The left (SVG) has native tooltips from and native drag. The right (Canvas) has quadtree powered hover tooltips. Performance profiling with DevTools will show SVG's "Recalculate Style" and "Layout" costs absent in the Canvas panel.

Pitfalls.

1. Mutating node/link arrays the simulation already owns

The simulation interns the source and target of each link as object references during forceLink initialisation. If you replace the links array without telling the simulation, the old references dangle.

Fix: call and, then.

2. Alpha decay confusion, "my graph won't stop jiggling"

You set during drag to keep the simulation hot, but forgot to reset it to on drag end. The simulation never cools.

Fix: in the handler, always call.

3. Canvas blur on HiDPI screens

You set instead of, so the canvas bitmap is lower resolution than CSS pixels. Everything looks soft.

Fix: always set, then. Render using logical pixels (W, H) everywhere after that.

4. Rebuilding the quadtree every tick is too slow

For very large n, rebuilding every tick costs noticeable CPU. The simulation fires 60 ticks/second while hot.

Fix: rebuild only when needed. If you only need hit testing after the simulation cools, build the quadtree once on the event. For live hover during animation, benchmark on your target hardware and consider rebuilding every 3, 5 ticks instead.

5. Forgetting that coordinates are relative to the element

with no second argument uses event.currentTarget. On a Canvas element that has been CSS scaled but not DPR scaled, the coordinates come back wrong.

Fix: pass the canvas element explicitly, or transform the result by dpr consistently.

6. Hierarchy layouts: calling the layout before

produces zero area rectangles because node.value is undefined.

Fix: call (or whatever accessor gives leaf size) before passing root to the layout.

7. Stack: missing keys cause NaN baselines

returns undefined for rows that do not have a key, producing NaN positions.

Fix: normalize your data so every row has every key (use ), or use d3.stackOffsetDiverging for data that legitimately has absent categories.

8. Treating fx/fy as optional for pinned nodes

You pin a node by setting. If you later set only but forget d.fy, the node is pinned vertically forever.

Fix: always null out both d.fx and d.fy together.

9. Using one big SVG for Canvas scale data

A common mistake after learning SVG is to reach for a container with ten thousand children when transitioning to Canvas patterns. SVG groups do not help Canvas performance; they only add DOM cost.

Fix: at Canvas scale, all drawing goes through ctx. There are no SVG elements for the marks layer.

10. Streamgraph stackOrderInsideOut requires pre sorted data

The InsideOut order algorithm re orders series internally, but the x axis order of rows must be stable (time increasing, for instance). Shuffled input produces crossing bands.

Fix: sort your data by the x key before stacking.

Terms Used.

Alpha (simulation), A number between 0 and 1 representing the simulation's "temperature". Forces scale with alpha; as alpha decays toward alphaMin, the layout cools and stops.

Alpha target, The value alpha decays toward. Set to 0 for normal cooling; set higher to keep the simulation running (during drag, for instance).

Barnes Hut approximation, The algorithm used by forceManyBody to approximate n body repulsion in O(n log n) rather than O(n²) by grouping distant nodes into a single super node using a quadtree.

Canvas (immediate mode), A bitmap surface where you issue draw commands and the browser retains only pixels, not objects. No DOM nodes accumulate; no per node style resolution occurs., Converts a nested plain object tree into D3's internal node structure with parent/children pointers, depth, height, and value fields., A spatial index that partitions 2D space recursively into four quadrants, enabling O(log n) nearest point lookup., An algorithm that takes tabular data and a list of series keys and produces pairs per series per row, ready for stacked area or bar rendering.

Fixed position (fx, fy), Setting d.fx and d.fy on a node overrides the simulation's computed position for that node, effectively pinning it in place.

Force, A function registered with the simulation that nudges node velocities at each tick. Examples: forceManyBody, forceLink, forceCenter, forceCollide.

Hit testing, Determining which data element, if any, lies under the cursor. Automatic in SVG (via DOM events); manual in Canvas (via quadtree or geometry checks).

Hybrid SVG/Canvas, A rendering pattern where Canvas paints the data marks and a transparent SVG overlay paints axes, labels, and annotations, combining the performance of Canvas with the text quality and theming of SVG.

Simulation (d3.forceSimulation), The engine that applies forces, integrates velocities, and emits tick events until alpha decays below a threshold.

Streamgraph, A stacked area chart with a wiggle baseline offset and InsideOut series order that minimises visual movement, making temporal flow legible.

Tick, One time step of the simulation. After each tick, node positions have been updated and the event fires.

Treemap, A layout that partitions a rectangle among leaf nodes proportionally to their values, revealing part to whole relationships in a space efficient form.

Going Deeper.

Force layouts
The D3 docs for describe every force, every parameter, and the nBodyStrength vs. collide trade off in detail. Read them carefully before tuning; unintuitive interactions between forces are the main source of "my graph explodes" bugs.
Mike Bostock's Observable notebooks on force directed graphs demonstrate alpha tuning and performance tricks interactively.

Hierarchy layouts
d3.partition in polar coordinates produces a sunburst. Applying a d3.arc generator to the values converts the layout to radial, one line changes.
d3.pack with padding produces circle packing layouts that communicate relative magnitude without explicit axes.

Canvas at scale
Study OffscreenCanvas and requestAnimationFrame for large animated datasets where even Canvas's single threaded draw loop becomes a bottleneck.
WebGL (via libraries like regl or PIXI.js) is the next tier beyond Canvas for millions of marks, using the GPU for geometry and shading.

Quadtrees
D3's quadtree supports for custom spatial queries (frustum culling, radius searches). For large static datasets, consider a static spatial index like rbush which may outperform a D3 quadtree rebuilt from scratch each frame.

Stack and streamgraph
Experiment with every variant. Diverging handles negative values; Expand normalises to 0,1 for percentage views; Silhouette and Wiggle are for streamgraphs.
Series order is as important as offset. d3.stackOrderAppearance works well for datasets where series appear and disappear over time.

Bridge to rung 10, Reusable Components

You now know how to wire a simulation, pick a renderer, and build spatial indexes. The final rung asks: how do you package all this into a component your team can drop into any project? Rung 10 teaches the closure based configuration pattern that makes a chart accept different data, different dimensions, and different themes without internal surgery, and how to integrate that component cleanly with React, Vue, or Svelte so that D3 owns the DOM it touches and the framework owns everything else.


Part 14. Responsive Reusable Chart Components.

Responsive, Reusable Chart Components.
From script to component: Turn a one off D3 chart into a configurable, responsive, accessible module your whole team can drop in anywhere.

Tier: Master Lesson handle: Refactor the running chart into a configurable component exposing chainable accessors (width, height, xValue, color) that re renders idempotently on resize, exposes ARIA labels, and drops cleanly into a framework component, then document its API as if publishing it for a team.

Intuition.

Imagine you have built a beautiful line chart. It works perfectly, for that one dashboard, on that one screen size, with that one dataset, wired up by you. Now your teammate wants to put it on a different page. Your manager wants a version with a different color. Someone else needs it to resize when the sidebar collapses. Suddenly you are copying and pasting, tweaking hardcoded numbers, and managing three diverging versions of what should be one thing.

The problem is not the chart logic. The problem is that you wrote a script, not a component. A script is instructions written for a specific moment. A component is a self contained object with a public API, clear boundaries, and the ability to be configured, mounted, updated, and unmounted by code it has never met.

The analogy that makes this click: think of a component the way you think of a physical instrument, say, a guitar amplifier. The amplifier does not know what song you are playing. It exposes knobs (gain, treble, bass, volume) and a single input jack. You configure it, plug in, and play. If you want a different sound, you turn a knob, you do not rewire the amplifier. And when you unplug it, it leaves no hum behind.

D3's closure based reusable chart pattern is that amplifier. The internal rendering logic is the circuitry you never touch. The chainable accessors are the knobs. The container element is the input jack. And idempotent re render means you can "replug" the same amplifier as many times as you want without noise.

This capstone lesson builds on every rung before it: selections (L2), the data join (L3), scales (L4), axes (L5), shape generators (L6), transitions (L7), interaction (L8), and the rendering substrate decision (L9). You are not learning a new D3 API here. You are learning how to organize everything you already know into something that survives contact with a real codebase.

What's Actually Happening.

The closure based configuration pattern.

The canonical pattern, articulated by Mike Bostock in his 2012 "Towards Reusable Charts" essay, uses a JavaScript closure to hold private state (configuration) while exposing a public render function and chainable setter/getters.

Every accessor follows the same contract: called with no argument, it returns the current value (getter); called with an argument, it sets the value and returns chart (setter). Returning chart is what makes chaining work:

You call the chart on a D3 selection, typically a div with bound data:

calls, which triggers, which iterates with selection.each, giving the render function both the DOM node and its bound data.

Idempotency: why is the key.

The pattern is the engine of idempotent rendering. On the first call there is no SVG, so the enter selection creates one. On every subsequent call the existing SVG is selected by the update selection and attributes are refreshed. Nothing is created twice. This is the same data join mental model from L3, applied to the structural scaffolding itself, not just the marks.

Every structural group (g.inner, ) is created the same way: join to, enter creates it once, merge keeps it. Attributes flow through the merge, so a call to followed by another will update the stroke color without touching the DOM structure.

Responsiveness: two strategies.

Strategy 1, viewBox scaling (pure CSS, zero JS resize)

Instead of setting width and height attributes, you set a fixed viewBox and let CSS scale the SVG:

The coordinate system is always. The browser scales the entire SVG proportionally, exactly as it scales an. This costs you nothing in JavaScript. The tradeoff: text and stroke widths scale too, which means a chart that looks crisp at 800px looks either too thin or too thick at 300px. It is the right choice for embeds, thumbnails, and situations where the chart's aspect ratio is fixed.

Strategy 2, ResizeObserver driven re render

You measure the container, update width (and optionally height), and call again. Because the render is idempotent, "calling again" is cheap, the data join diffs only what changed.

On every resize event, mutates the closure variable and returns chart, which immediately receives from D3. The render runs, the scales recompute, the axes redraw, the path redraws, all in one synchronous pass.

Throttle or debounce if your chart is expensive to render. A 16ms debounce (one animation frame) eliminates the jank of repainting sixty times per second during a smooth drag.

The tradeoff over viewBox: more code, more JS work on resize, but full control, text size stays fixed, stroke widths stay fixed, axes reformat ticks to fit the new width.

Integrating with React.

React and D3 both want to control the DOM, and letting them fight produces bugs. You have two clean options.

Option A, React owns the DOM, D3 is pure math

React renders the SVG. D3 is used only for its non DOM utilities: scales, axis tick arrays, path generators, format functions. This is the approach libraries like Recharts and Nivo take.

Axes are the awkward part: d3.axisBottom mutates a DOM node. Either write a small component that uses a ref and useEffect to call the D3 axis generator on mount/update, or compute tick positions manually and render them as JSX. Both are valid; the useEffect + ref approach preserves all D3 axis formatting.

Option B, D3 owns the DOM inside a ref, React wraps the container

React renders a single and steps aside. D3 owns everything inside it. On mount and on prop changes, a useEffect calls the chart function.

The useEffect dependency array mirrors what the closure accessors expose: when either changes, React re runs the effect, D3 re renders idempotently. The component boundary is clean, React handles lifecycle, D3 handles pixels.

This option is best when you already have a mature D3 chart and want to drop it into React without rewriting it.

Integrating with Svelte.

Svelte's model is a better fit for Option B. You get an onMount lifecycle hook and reactive statements that run when dependencies change:

The reactive statement fires whenever data or color change, which calls draw, which calls the D3 chart. Svelte's compile time reactivity and D3's idempotent render work together naturally.

Accessibility: the non negotiable layer.

A chart with no accessibility features is invisible to screen readers, keyboard navigators, and users in high contrast mode. Production work requires at minimum:

Structural ARIA

The element is the short accessible name; is the longer description. Both are read by screen readers before the SVG content. The tells assistive technology to treat the whole SVG as a single image and not traverse its children.

Focusable marks for keyboard navigation

For charts with individual marks (bars, points, arcs), make each mark focusable:

A user pressing Tab can now navigate point by point. Add a focus event handler that shows a tooltip (the same function your mouseover calls) and you get keyboard accessible interaction nearly for free.

Color contrast

Never use color alone to encode meaning. Pair color with texture (stroke pattern, fill pattern), shape (circle vs. triangle vs. square), or a direct label. For the colors you do use, verify contrast ratios against the background meet WCAG AA minimums (at least 3:1 for large graphical objects). Tools like the WebAIM Contrast Checker take two hex codes and tell you the ratio immediately.

Prefers reduced motion

Users who have enabled reduced motion in their OS expect no gratuitous animation. Check the media query before starting a transition:

Duration zero means the attribute changes instantly, the data join still runs, the DOM is still correct, but no animation plays.

Packaging and API documentation.

A component you cannot explain is a component no one will use correctly. Document every accessor in a JSDoc block at a minimum:

For a team facing package, write a short README section with:
a minimal working example (copy paste runnable)
a table of every accessor, its type, its default, and a one line description
a note on which version of D3 the module expects (peer dependency)

If you publish to npm, export the factory function as the default export and list, and as peer dependencies so consumers can tree shake the parts they need.

The Workflow (copy this).
Audit the existing chart script. List every magic number (widths, heights, margins, colors), every hardcoded accessor, and every assumption about the container. These become your accessor API.
Wrap in a factory function. Move all the code inside. Nothing changes in behavior yet.
Lift magic numbers to closure variables. Convert each hardcoded value to a let at the top of the factory. Give each a sensible default.
Write the render function. Move all DOM manipulation into. The chart function calls.
Make the scaffold idempotent. Replace every bare with a triple. Test by calling twice on the same container, the DOM should not duplicate.
Add chainable accessors. For each closure variable, add the getter/setter function to chart. Return chart from setters.
Add ResizeObserver. Create a helper or a standalone function that observes the container, reads contentRect.width, sets, and calls. Debounce to one animation frame.
Add ARIA. Set and on the SVG. Append and. Add tabindex and to individual marks. Check before any transition.
Wire into your framework. Wrap in a React useEffect or a Svelte onMount + reactive statement. Confirm that prop changes trigger a re render and that unmounting does not leak the ResizeObserver.
Write the API table. Document every accessor: name, type, default, description. Write one minimal runnable example. Add a changelog stub.

Produce the Artifact.

Below is a complete, self contained lineChart.js module. Copy it, run it against any array of objects, and it works out of the box. Every section is labeled.

Usage, vanilla JS:

Usage, React:

API reference table:

Pitfalls.

Pitfall 1, Calling directly inside the render function

Every time you call the chart, bare calls add duplicate SVGs, groups, and paths. The fix is always the idempotent triple. Run the chart twice on the same container and inspect the DOM, if you see duplicates, you have a bare append somewhere.

Pitfall 2, Storing DOM references in the closure

It is tempting to cache in the outer scope. This breaks when the same chart factory is called on multiple containers, they all share the same svg variable and only the last one wins. All DOM references must be scoped inside render, derived fresh each call via the idempotent select pattern.

Pitfall 3, Forgetting to disconnect the ResizeObserver

A ResizeObserver holds a reference to the callback closure, which holds the data. If you mount a chart in a framework component without disconnecting on unmount, you leak both the observer and the dataset. Always return a cleanup function (useEffect return value in React, onDestroy in Svelte) that calls.

Pitfall 4, The React double useEffect re render loop

If your useEffect dependency array contains an object (the data array, the margin object), React compares by reference. A parent that reconstructs data on every render will trigger the effect on every render, causing continuous re paints. Fix: memoize the data with useMemo, or move data construction outside the component. Arrays and objects as deps are almost always wrong without memoization.

Pitfall 5, Using viewBox when you need adaptive ticks

viewBox scaling is great for aspect ratio preservation but the D3 axis still computes tick density based on the coordinate system width you gave it, not the rendered CSS width. At small CSS widths, ticks will overlap because the axis thinks it has 800px of space. Fix: if you use viewBox, still call. You can measure renderedCSSWidth once after mount via.

Pitfall 6, Color only encoding

If the only difference between two series is their fill color, a person with red green color blindness (roughly 8% of men) cannot distinguish them. Add a stroke dasharray pattern, a different shape marker, or a direct label to each series. This is not a nice to have, it is a legal requirement in many government and enterprise contexts (WCAG 2.1 success criterion 1.4.1 "Use of Color").

Pitfall 7, Hardcoding the title inside the chart factory

If you pass the same chart instance to two containers (two different chart instances from the same factory, with different values), their elements will be correct. But if you accidentally share one instance across containers and then call, both containers re render with the new title on the next. Each chart should be its own factory call.

Pitfall 8, Ignoring for enter transitions

It is easy to check the media query for update transitions (you already have the call) and forget that enter animations, paths starting from length 0, circles scaling in, also fire on first render. Wrap all enter time animations in the same reduced check.

Terms Used.

Closure based configuration pattern, A JavaScript pattern where a factory function returns a render function with access to private configuration variables via closure scope. The configuration variables are exposed through public getter/setter methods attached to the render function.

Chainable accessor, A method that acts as both getter and setter: called with no argument it returns the current value; called with an argument it sets the value and returns the object to allow method chaining.

Idempotent render, A render function that produces the same DOM state regardless of how many times it is called with the same inputs. Achieved in D3 via the pattern for structural elements.

ResizeObserver, A browser API that fires a callback whenever the observed element's content rectangle changes size. The right tool for responsive charts that need to re render (not just scale) when the container resizes.

viewBox scaling, An SVG technique where the coordinate system is declared at a fixed size via the viewBox attribute, but the SVG element itself stretches to fill its container via CSS. Everything inside scales proportionally, including text and stroke widths.

Peer dependency, A package declared as peerDependencies in package.json, meaning the consuming project must supply it. D3 modules should be peer dependencies of a reusable chart package so the consumer's tree shaking covers both the app code and the chart code.

WCAG (Web Content Accessibility Guidelines), The international standard for web accessibility, published by the W3C. Criteria relevant to data visualization include 1.4.1 (Use of Color), 1.4.11 (Non text Contrast), and 2.1.1 (Keyboard)., An ARIA attribute that provides an accessible name for an element, used when the visible label is absent or insufficient. On an SVG, it pairs with to expose a text description to screen readers., A CSS media query (and equivalent JS matchMedia check) that reflects the user's OS level preference to minimize animation. Charts should respect it by setting transition durations to zero.

Factory function, A function that creates and returns new objects (or functions) without using the new keyword. lineChart is a factory: each call produces an independent chart closure with its own configuration state.

Data join (structural), The application of D3's enter/update/exit pattern to structural SVG elements like and, not just data marks. Binding ensures exactly one instance of each structural element exists.

Option A / Option B (React integration), The two clean strategies for combining React and D3: Option A has React own the DOM and uses D3 as a pure math library; Option B gives D3 full DOM ownership inside a ref container, with React managing the lifecycle wrapper.

Going Deeper.

The pattern this lesson teaches, close a configuration, expose an API, render idempotently, is not unique to D3. It is the foundation of every charting library ever written. Once you can write it from scratch, reading a library's source code (Observable Plot, Vega Lite, Recharts) stops being intimidating and starts being informative.

What to study next:
Observable Plot, Mike Bostock's successor to hand rolled D3 charts. It takes the same composable philosophy and builds a higher level grammar on top of it. Read its source and you will recognize every pattern from this curriculum.
Testing D3 components with jsdom or happy dom, Render your chart in a headless DOM and assert that the correct number of or elements exist with the expected attributes. This turns your idempotent render into a unit testable function.
The Vega Lite specification, A JSON grammar for interactive visualizations that compiles to Vega (which compiles to D3). Understanding the spec shows you what a "full declarative layer" above D3 looks like and where that abstraction is worth the opacity.
Canvas rendering with OffscreenCanvas and workers, For charts with tens of thousands of marks (covered conceptually in L9), move the Canvas rendering to a Web Worker via OffscreenCanvas. The D3 math (scales, layouts, generators) runs on the main thread; the pixel pushing runs off it.
ARIA live regions for updating charts, When a chart updates in response to a user action, screen reader users may not notice. Announce the update with an ARIA live region  containing a summary of what changed.

This curriculum ends here at the component boundary, but real D3 mastery is iterative: you ship a chart, a user finds a broken edge, you fix the accessor, the next developer understands the API immediately and extends it without touching the internals. That feedback loop, ship, observe, refine, document, is what separates a tool from a toy.

Rung 10 of 10, D3.js: Data Driven Documents
Previous: L9, Layouts and the SVG/Canvas Decision


Part 15. Debug.

D3.js: Debugging at Staff Level.
A playbook for the four questions every broken D3 chart reduces to, wrong data, wrong scale, wrong attributes, or wrong rendering target, and how to reach the answer in minutes instead of an afternoon.

D3 debugging is unusual because D3 throws so few errors. It computes numbers and writes strings into DOM attributes; if you hand it garbage, it computes garbage and writes it without complaint. A blank chart is almost never a crash, it is a NaN in a path, a scale with an empty domain, or marks painted three thousand pixels off screen, all of which are perfectly valid states the browser renders as nothing. The staff level skill here is refusing to guess: every symptom traces to one of a small number of failure classes, and each class has a fast, decisive probe. This doc is that decision structure. It assumes you know the concepts and have the instrument panel at hand.

How this layer fails.

D3's characteristic failure modes are specific and worth memorizing, because they don't look like normal JS bugs:
The silent NaN cascade. An accessor returns undefined (missing field, mistyped key, a string that didn't coerce), it flows into a scale, the scale returns NaN, and the NaN lands in a d string or an x/y attribute. One NaN in a path voids the entire path silently. No throw, no warning, just an absent line. This is the single most common D3 bug and the one that most reliably wastes newcomers' time.
The empty or degenerate domain. A scale built before data arrives, or from the wrong accessor, gets a domain of or. Every input then maps to the same pixel or to NaN. Every mark stacks on one line, or the chart is blank.
The margin convention mismatch. The plotting group isn't translated by the left/top margin, or the scales' ranges don't account for it, so the data draws in the margin, the axes draw over the data, or half the chart clips past the edge.
The broken data join. A missing or wrong key function makes D3 match data to elements by index, so on update the wrong datum binds to the wrong node, bars keep their old identity, transitions animate to nonsense, and a removed middle item leaves a survivor wearing the deleted item's data.
The stale closure. An event handler or transition callback captured an old scale, an old dataset, or an old dimension, and keeps using it after a resize or data change. The chart looks right until you interact with it, then behaves as if it's a render behind.
The z order / hit target trap. Marks render correctly but interaction is dead or wrong because a later appended element covers them, or pointer events land on the SVG background instead of the thin mark, or an overlay rect eats every event.
The rendering target ceiling. Everything is correct and it's simply too slow, hundreds or thousands of SVG nodes the browser must lay out and paint every frame during a transition or drag. This is not a bug in your logic; it's a wall you hit, and the fix is architectural.

The triage sequence, the first fifteen minutes.

Do these in order. The order is not arbitrary, each step is the cheapest test that can rule out the largest region of the search space still standing.
Open the console and check for actual errors first. Rare in D3, but if something did throw (a on a null selection, a missing import), nothing downstream matters. Clear this in ten seconds before assuming a silent failure.
Inspect the DOM: do the nodes exist? This is the master fork. Zero marks where you expect many becomes the bug is upstream of rendering (empty data, join never entered, wrong container selected). Marks present but chart wrong becomes the bug is geometry or style. You have just halved the problem, and everything after this branches on which side you landed.
If nodes exist but sit wrong, interrogate the scales in the console. Call each suspect scale at its domain min, middle, and max. Wrong pixels out means the bug is in the scale, bad domain, inverted range, forgotten margin. This is faster than any DOM spelunking and it's where most "renders but wrong" bugs die.
If a path based mark is missing, read its d and search for NaN. Finding it points you straight at a bad accessor or an out of domain value; not finding it points you at styling (fill/) or geometry vs curve.
If it renders correctly but feels bad, stop debugging correctness and start profiling. Record the exact interaction and read scripting vs paint. Do not optimize before you've localized the phase.

The discipline is that you never skip step 2 to chase a hunch. Nine times out of ten the hunch is about geometry and the actual bug is an empty array, and the DOM tells you that before you've formed a theory.

Localizing the fault, cutting the search space.

D3 has a natural pipeline, data becomes accessor becomes scale becomes generator becomes attribute becomes DOM becomes paint, and every bug lives at exactly one stage. Bisection here means picking a point in the middle of the pipeline and asking "is the value correct here?"
The pipeline bisection. The midpoint is the scale. Feed a known datum through the accessor and read the raw value (data side); feed that value through the scale and read the pixel (render side). If the pixel is right, the bug is downstream (generator, attribute binding, styling, z order). If the pixel is wrong, the bug is upstream (data, accessor, domain). One probe, half the pipeline eliminated.
Shrink the dataset to one row. Most join, scale, and geometry bugs reproduce with a single datum, and a one row chart is trivially inspectable, you can hold the entire expected DOM in your head and compare. If the bug only appears with many rows, that itself is the diagnosis: it's a key function, ordering, or performance problem, not a per mark logic error.
Bisect the join by selection. When an update goes wrong, log or inspect the enter, update, and exit selections separately. Which one is empty when it shouldn't be, or populated when it shouldn't be? A phantom exit means your key function is producing new keys for old data; a phantom enter means the reverse.
Freeze the animation. Transition bugs are moving targets. Cut the duration to zero (or step the state manually) and check whether the final state is correct. A correct final state means the bug is in the interpolation/timing; a wrong final state means it's an ordinary render bug that the motion was merely disguising.
Bisect SVG vs. Canvas by re rendering statically. For a Canvas chart behaving oddly, render the same data to SVG once. If SVG is correct and Canvas isn't, the bug is in your manual draw loop or hit testing, not in the data or scales, you've isolated it to the rendering target.

The hard bugs.

The disappearing path (the NaN void). A line renders one day and vanishes the next after a data change. The classic nightmare because it fails totally and silently, and the offending datum is often one row out of hundreds. Corner it by reading the d string and searching for NaN, its presence confirms the class instantly, then bisect the data: the poison is usually a null, a missing field, or a string that stopped coercing to a number after an upstream schema drift. A staff engineer doesn't hunt row by row; they add a finite number assertion at the accessor so the next bad row throws a named error at the boundary instead of silently voiding the path.

The wrong datum on update (key function heisenbug). The chart is perfect on first render and corrupts only on update, bars animate to impossible heights, a deleted middle item leaves a survivor wearing its data. It's a heisenbug because a static screenshot looks fine; the bug lives in the transition between states. Corner it by inspecting datum on a specific node before and after an update: if a node's datum identity jumps, D3 is matching by index because your key function is missing or non unique. The fix is a stable key derived from the data's real identity, never the array index.

The stale closure interaction bug. Everything works until the container resizes or the data reloads, after which hover, brush, or zoom behave as if the chart were a step behind, because a handler closed over the old scale or old dimensions. Prod and mobile only flavored, since it often needs a real resize to trigger. Corner it by checking, inside the handler, whether the scale it references is the current one; the tell is that the handler's math is internally consistent but consistently offset by the amount the chart changed. The fix is to read scales/dimensions fresh at event time or re bind handlers on every render, not capture them once.

The invisible but present mark (style/z order). Nodes exist in the DOM with correct geometry, yet you see nothing, or you see the mark but can't interact with it. The maddening part is that every value you inspect is correct, the bug is in what's on top or what's painting the fill. Corner it by hovering the node in the DOM inspector and watching where it highlights in the viewport: if it highlights in the right place but is invisible, it's fill/stroke/opacity; if a different element highlights when you click where the mark is, it's z order or an overlay eating events. Attribute correctness tools will never find this; only the visual highlight correlation does.

The performance wall (SVG node count ceiling). The chart is correct and slowly becomes unusable as the dataset grows, dragging a force graph judders, a transition drops frames. Not a logic bug; a scaling wall. Corner it with the profiler: watch paint/composite climb with node count while scripting stays flat, which is the empirical proof (not a rule of thumb) that per node SVG cost now dominates. A staff engineer resists micro optimizing the D3 code, the honest fix is the rung 9 move to Canvas for the marks (keeping SVG for axes) with quadtree hit testing, and they make that call from the profile, not from a guess about "how many is too many."

False trails.

These symptoms reliably send people at the wrong cause. Knowing them saves the afternoon:
"The chart is blank, so my drawing code is broken." Nine times out of ten the drawing code is fine and the data array is empty, a failed fetch, a filter that removed everything, a wrong property path. Check the join input before you touch a single.
"The line is jagged/too smooth, so my data is wrong." Often the data is fine and you chose the wrong curve interpolator. An over smoothing curve invents motion between points; a stepped curve hides real slope. Read whether the path bends where the data is flat before blaming the numbers.
"Marks are stacked on one pixel, so the join is broken." Usually the join is fine and the scale's domain is degenerate, built before data, or from the wrong accessor, collapsing every input to one output. Check the domain, not the join.
"Hover is broken, so my event handler has a bug." Frequently the handler is correct and never runs because a transparent element sits on top, or the mark is too thin to hit. It's a z order / hit target problem masquerading as a logic problem.
"It's slow, so my D3 code is inefficient." Sometimes, but just as often the browser is paint bound on too many SVG nodes and no amount of tightening your JavaScript will help. Profile before you optimize; scripting bound and paint bound have opposite fixes.
"It looks fine, so it's accessible." Visual correctness says nothing about the accessibility tree. A perfect looking chart can be an announced as nothing void to a screen reader and unreachable by keyboard.

When to stop debugging.

Root causing is a luxury of a calm system. If a chart is breaking a live dashboard, throwing on real user data, freezing the tab, rendering wrong numbers people are making decisions on, a staff engineer stabilizes first and diagnoses second. The judgment call: if the failure is bounded and cosmetic (one chart type looks off), keep debugging; if it's unbounded or decision corrupting (the tab hangs, or the numbers are wrong rather than merely ugly), mitigate now.

Mitigation for a data visualization layer is usually cheap and safe: revert to the last known good chart build, or feature flag the broken chart down to a simpler fallback (a table of the same data, or the previous chart type), so users see correct information in a plainer form rather than confident nonsense. A wrong chart is worse than no chart, because it looks authoritative, so when in doubt about correctness, degrade to something that can't lie.

Preserve evidence while you stabilize. Before you roll back, capture the exact failing input, the data array that poisoned the render, the container dimensions, the browser and viewport, and a copy of the generated SVG or the console error. D3 bugs are overwhelmingly data shaped: the same code renders fine on yesterday's data and breaks on today's, so the failing dataset is the whole bug, and losing it means reproducing the incident from scratch. Snapshot the input, roll back the render, then debug the captured input in a calm environment against a committed test, which is also how it becomes a regression test so the same NaN never voids the same path twice.

See also.
Tools, the instrument panel these moves depend on.
Concepts ladder, the failure classes map onto the ladder's rungs.
Debugging, the general systematic debugging discipline this specializes.
Browser rendering pipeline, why paint cost, not scripting, is often the real wall.
Web performance, profiling and frame budgets beyond charts.


Part 16. Tools.

D3.js: Tools.
The staff engineer's instrument panel for D3, what you reach for when a chart renders blank, animates wrong, or melts the frame rate, and what to wire up before any of that happens.

D3 has almost no runtime of its own to inspect, it is a library of pure functions that compute numbers and a thin wrapper over the browser's DOM API. That is the key mental shift for tooling: there is no "D3 inspector." Your instruments are the browser's own, plus a handful of habits for interrogating scales, selections, and generated geometry directly in the console. The chart on screen is just SVG (or Canvas pixels) that D3 wrote; every bug is either wrong data, a wrong scale, wrong attributes on real DOM nodes, or a rendering target mismatch. Your tools exist to answer which one.

If the terms below feel unfamiliar, ground yourself in the concepts ladder and the dictionary first, this doc assumes you know what a scale, a data join, and a generator are.

The toolbox at a glance.

Core tools, deeply.

The Elements panel (DOM inspector).

What it is: the live tree of nodes D3 has written into the page, every, with its current attributes and computed styles.

How a staff engineer actually uses it: not to admire the tree, but to falsify a hypothesis fast. The first question on any broken chart is binary: did the nodes get created or not? Expand the SVG. If you see zero where you expect twelve bars, the bug is upstream, your data join never entered, or received an empty array. If you see all twelve rects but the chart is blank, the nodes exist and the bug is geometry or style, a scale returning NaN, a fill of none, a height of, or marks painted outside the viewBox. That single fork, "no nodes" vs. "nodes but wrong", cuts your entire search space in half in ten seconds, and the Elements panel is the only tool that answers it directly. Hover a node to see it highlighted in the viewport; a mark drawn at negative y or beyond the SVG width highlights off screen, which instantly explains an "invisible" chart.

One power move: select a suspect node in the panel so it binds to the console's $0, then evaluate to see the exact datum D3 bound to that specific element. You are now looking at the join from the element's side, you can confirm the third bar really carries the third data row and not, say, a stale row left over from a bad key function.

Blind spot: the Elements panel shows you the current DOM, not why it got that way and not what D3 intended. It cannot show you the enter/update/exit split, cannot show you a scale's domain, and, critically, shows nothing useful for Canvas, where there are no per mark nodes at all, only a single bitmap. For Canvas charts the DOM inspector goes dark and you fall back to the console and redraw logging.

The console (with live selections and scales).

What it is: a REPL with your page's D3, scales, and data in scope, the closest thing D3 has to a debugger.

How a staff engineer actually uses it: D3's functions are pure, so you can reproduce any suspicious output in isolation. Marks stacked in the wrong place? Call the scale by hand: type and and read the pixel outputs. If isn't near the bottom of your plot area, your range is inverted or your domain is wrong, you have found the bug without touching the chart. This is the single highest leverage D3 debugging habit: treat every scale as a function you can spot check at its boundaries. Same for generators, feed one datum through and read the returned path string. Keep your important scales and the chart's data reachable (not trapped in a closure) precisely so you can do this; a scale you can't call from the console is a scale you can't debug.

One power move: log the two ends and one middle of a scale's domain through the scale in one line and eyeball monotonicity, for a band scale, also read and. A band that renders bars of width NaN or almost always traces to a domain built from the wrong accessor or a paddingInner of exactly, and this three value probe surfaces it immediately.

Blind spot: the console tells you what a function returns now, with the values you feed it, it cannot tell you what values the chart fed it at render time if those came from a transient state (a datum mid transition, a pointer event that already fired). For timing and event dependent bugs the console can mislead, because you're re running the function in a calmer world than the one the bug lived in.

The generated d attribute (path geometry).

What it is: the string a line/area/arc generator writes into a 's d attribute, the actual instructions the browser follows to draw the curve.

How a staff engineer actually uses it: when a line or area silently disappears, the d string is the crime scene. Select the path, read its d, and scan for the letters NaN. A single NaN anywhere in a path string voids the entire path, the browser draws nothing, no error thrown. This is one of D3's most common and most confusing failure modes precisely because it fails silently and totally. Finding NaN in d tells you an accessor returned undefined for at least one datum (a missing field, a mistyped key, a string where a number was expected) or a scale received a value outside a domain it couldn't handle. You then walk back from d becomes accessor becomes data, rather than staring at a blank chart guessing.

One power move: if the d string is clean but the shape is still wrong, you likely have a curve vs data mismatch, read whether the path bends where the data doesn't (an over smoothing interpolator inventing motion between points) or jumps where you expected a gap (a missing guard bridging a null). The geometry itself, read literally, distinguishes "wrong numbers" from "wrong curve."

Blind spot: the d string is downstream of everything, it confirms the geometry is broken but names no cause on its own. It also says nothing about styling: a perfectly correct path with and is invisible for reasons the geometry will never reveal.

The performance profiler.

What it is: a flame chart recording of where the main thread spends time, scripting, style, layout, paint, composite, over a slice of interaction.

How a staff engineer actually uses it: you reach for it only once you've decided the bug is speed, not correctness, and you reach for it with a specific frame in mind, record, reproduce the jank, stop, and look for the tall bars. In D3 the usual culprits are legible: a transition that's re running a data join every tick, a force simulation doing O(n²) charge calculation on too many nodes, or a resize handler firing a full re render on every pixel of a drag instead of being debounced. The profiler tells you which phase dominates, if it's "Scripting," your D3 code is the problem; if it's "Paint" and "Composite," you're asking the browser to repaint too much SVG and the fix is architectural (fewer nodes, or Canvas), not algorithmic.

One power move: watch the split between scripting and paint as you scale element count. If scripting stays flat but paint climbs with every added mark, that is the empirical signal, not a rule of thumb, that you've crossed into the territory where SVG's per node cost dominates and the rung 9 SVG to Canvas switch pays off.

Blind spot: the profiler measures the browser's work, not the appropriateness of the visualization asking for it. It will happily show you a beautifully optimized render of a chart that's animating a thousand things no human can perceive. It answers "is this fast?" never "should this be happening at all?"

The accessibility inspector.

What it is: the tooling that surfaces the accessibility tree, the name, role, and states the browser exposes to assistive technology, plus contrast checks.

How a staff engineer actually uses it: an SVG chart is, by default, an accessibility void, a screen reader announces "image" or nothing. You use the a11y inspector to confirm the chart carries a with a real accessible name (from a ), that a longer describes the data, and, for the rung 10 focusable marks pattern, that individual data marks actually appear in the accessibility tree and take keyboard focus in a sensible order. You also run every categorical color against contrast thresholds here, because a colorblind safe palette that fails contrast against the background is still unreadable.

One power move: tab through the chart with the a11y tree open and watch focus move. If focus skips the marks entirely, or lands on them in DOM order rather than visual/data order, you've found an interaction bug that no visual inspection would ever reveal, the chart looks perfect and is unusable without a mouse.

Blind spot: the inspector validates presence and structure of accessibility metadata, not quality. It cannot tell you whether your actually conveys the insight the chart carries, or whether "data point 47 of 200" is a meaningful thing to announce. Machine checkable a11y is the floor, not the ceiling.

Choosing under pressure, which tool first.
Chart is completely blank. DOM inspector first, always. The no nodes vs nodes but wrong fork is the fastest bisection you have, and every other tool is premature until you know which side you're on.
Marks render but sit in the wrong place / wrong size. Console first. Call the offending scale at its domain boundaries. Wrong pixels out of a scale is a five second confirmation; hunting through the DOM for a positional bug is minutes wasted.
A line, area, or arc vanished but bars/circles are fine. Go straight to the d attribute and search for NaN. Generator output is a different failure class than positional bugs, and reading d skips the entire guessing phase.
It renders correctly but stutters, drags heavily, or drains battery. Performance profiler, with a recording scoped to the exact interaction. Decide scripting vs paint before touching code, the fix for each is completely different (algorithm vs. rendering target).

Setup that pays rent.

The staff move is that the incident is not the time to add observability, by then the state that caused it is gone. Wire these up while the chart is calm:
Keep scales and data reachable, not closure trapped. During development, hang the chart's scales and its bound data off a debug handle so you can call x, y, and inspect the array from the console without a rebuild. A scale you cannot invoke live is a scale you will debug blind at 2am.
Assert your accessors early. Validate that numeric accessors return finite numbers before they reach a generator, so a bad field throws a named error at the data boundary instead of silently poisoning a d string three layers down. Catching NaN at the source turns D3's worst silent failure mode into a loud one.
Instrument the render entry point. Have the render function log (behind a debug flag) how many data rows it received and how many marks entered/updated/exited. When a chart goes wrong in production, "the join received zero rows" vs. "the join received rows but nothing entered" is the whole diagnosis, and you want it in a log, not reconstructed after the fact.
Wire the ResizeObserver and the reduced motion gate from day one, not as a polish pass. Both are load bearing for correctness (reflow, and the motion accessibility fallback), both are easy to forget, and both are painful to retrofit into a chart whose sizing and animation assumptions hardened around their absence.
Pin a colorblind safe, contrast checked palette as a shared constant. Choosing colors under deadline is how inaccessible charts ship. Decide the palette once, verify it against contrast thresholds once, and reuse it everywhere.
Snapshot test the generated SVG for a fixed dataset. A committed snapshot of the output SVG turns "did my scale refactor move every bar two pixels" from a visual diff hunt into a failing test, the cheapest regression net D3 offers.

See also.
Debugging at staff level, the playbook that uses these instruments.
Concepts ladder and Dictionary, the terminology this doc assumes.
Browser rendering pipeline, why SVG repaint cost climbs with node count.
Web performance, profiling and frame budget discipline beyond charts.
Accessibility, the a11y tree, contrast, and keyboard navigation in depth.


Part 17. Dictionary.

D3.js, Data Driven Documents: Dictionary.
Exhaustive alphabetical glossary of D3 terms of art. Entries are self contained; cross references appear in italics. Version specific API details change release to release, always verify against the current D3 docs.

A.

accessor function
A plain JavaScript function that extracts a value from a datum, typically written as. Accessors are passed to shape generators, scales, and other D3 helpers so the library knows which property to read; separating data shape from rendering logic is a core D3 idiom.

ambient transform
A CSS or SVG transform applied to a container group  that shifts the coordinate origin for all child elements. The margin convention uses ambient transforms to push the inner plot area away from the SVG edge.

arc generator, produces SVG path data for circular or annular wedges. You set innerRadius, outerRadius, startAngle, and endAngle either as constants or accessor functions; the generator then returns a d string suitable for a element. Typically used together with the pie generator.

area generator, draws a filled region between two lines (an upper boundary and a lower baseline). You configure it with x, y0 (baseline), and y1 (top line) accessors, plus an optional curve interpolator, then call it on an array of data to get an SVG path d string.

ARIA (Accessible Rich Internet Applications)
A W3C standard for annotating interactive elements with roles, labels, and states that screen readers can interpret. In D3 charts you add ARIA attributes (, ) directly to SVG elements or a wrapper to give non visual users equivalent information.

attrTween
A transition method  that animates an SVG or HTML attribute by supplying a custom tween factory function. Unlike attr, which interpolates between two end states, attrTween gives you full control over the per frame value.

axis generator
A function produced by that, when called on a selection, appends an SVG axis (line, ticks, tick labels) derived from the attached scale. You configure it with, etc., then call it inside a chain.

B.

band scale, maps a discrete set of string values (e.g., category names) to evenly spaced numeric bands within a continuous output range. Key properties: bandwidth (width of each band), paddingInner, and paddingOuter. Essential for bar charts.

bisector, wraps JavaScript's binary search algorithm for use with D3 data arrays. Returns an object with and methods that find the insertion index for a value in a sorted array, enabling nearest datum lookups for mouseover interactions.

brush
/ /, an interactive component that lets users drag select a rectangular (or 1 D) region on the chart. The brush emits start, brush, and end events whose selection property gives the pixel coordinates of the chosen region, which you then invert with a scale to get data coordinates.

C.

Canvas
The HTML element, an imperative, pixel based drawing surface. D3 works with Canvas by using its scales, generators, and data join logic to compute values, then calling Canvas 2D context methods (, etc.) directly. Canvas is faster than SVG for tens of thousands of marks but loses SVG's DOM based interactivity and accessibility.

charge force, simulates an n body attraction (positive strength) or repulsion (negative strength, the default) between all nodes in a force simulation. Negative charge pushes nodes apart; positive charge causes them to cluster. Computationally approximated with a quadtree for performance.

clip path
An SVG element that masks its children to a defined shape. In D3 you typically define a clip path rect matching the inner plot area and apply it to the marks layer so data elements don't overflow the axes when panning or zooming.

collision force, prevents nodes in a force simulation from overlapping by treating each node as a circle of the given radius. The radius can be a constant or an accessor function per node.

continuous scale
Any D3 scale that maps a continuous numeric or temporal input domain to a continuous output range: linear scale, log scale, power scale, time scale, sequential scale. Contrast with ordinal scale and band scale.

coordinate system
In D3/SVG, the default origin (0, 0) is the top left corner; x increases rightward and y increases downward. Because data values usually increase upward, y scales are typically inverted.

curve interpolator
An object (e.g., d3.curveLinear, d3.curveCatmullRom, d3.curveStep) passed to a line generator or area generator via to control how path segments are drawn between data points. Different curves trade smoothness for accuracy to the underlying data.

D.

d3 array
The D3 module providing statistical and array manipulation utilities: d3.min, d3.max, d3.extent, d3.sum, d3.mean, d3.median, d3.group, d3.rollup, d3.bin, etc. These are the building blocks for summarizing data before binding it to the DOM.

d3 format
A sub library  that returns a number formatting function using a printf inspired mini language. Specifiers control padding, precision, prefix (k, M), and notation (e, $). Example: becomes. Also used as a tick format for axes.

d3 interpolate
The module exposing and type specific variants (d3.interpolateNumber, d3.interpolateRgb, etc.). Given a parameter t in 0, 1, they return a blended value; transitions use these under the hood for every animated attribute.

d3 scale chromatic
A companion module providing sequential, diverging, and categorical color schemes (e.g., d3.schemeTableau10, d3.interpolateViridis). Pass an interpolator to sequential scale or slice a scheme array for an ordinal scale.

d3 shape
The module housing shape generators: line generator, area generator, arc generator, pie generator, stack, symbol, link generators, and curve interpolators.

d3 zoom
Module exposing, the zoom behavior.

d3.pointer, extracts the mouse or touch position relative to the specified container element from a DOM event. Replaced the older d3.mouse and d3.touch helpers. Used inside event handlers to translate pointer coordinates into data space via scale.

d3.select
See selection.

d3.selectAll
See selectAll.

data binding
The act of associating a JavaScript datum with a DOM element via D3's data join mechanism. After binding, each element carries its datum in the data property, accessible in callbacks as the first argument (d). Binding is performed by calling on a selection.

data join
The core D3 pattern in which an array of data values is reconciled with a set of DOM elements. computes three sub selections, enter selection, update selection, and exit selection, representing new data without elements, matched pairs, and old elements without data, respectively.

defined accessor
on a line generator or area generator, a boolean returning function called for each datum. When it returns false, the generator inserts a gap in the path (lifting the pen) rather than drawing through missing or null values.

delay, sets how many milliseconds to wait before a transition begins, either as a constant or a function of. Staggering delays by index  creates a cascade animation effect.

diverging scale, maps a continuous domain with a meaningful midpoint (e.g., −100 to +100 centered on 0) to a color or value that diverges from the center outward. Pairs with diverging color schemes like d3.interpolateRdBu.

domain
The input space of a scale, the set of values it accepts. For continuous scales, expressed as. For ordinal/band scales, an array of discrete values. Setting an accurate domain ensures the scale maps data faithfully to visual output.

E.

easing
A function of the form that remaps linear animation progress (0 to 1) to a non linear curve, producing acceleration or deceleration effects. D3 ships easing functions such as d3.easeCubicInOut, d3.easeElasticOut, and d3.easeLinear. Applied via.

enter selection
The subset of a data join containing placeholder nodes for data points that have no corresponding DOM element yet. Call on the enter selection to create new DOM nodes for new data. After or manual, these nodes are merged into the update selection.

event handler
A callback attached with. The handler receives, the raw DOM event and the bound datum. Use event for pointer coordinates, modifier keys, and; use d to read the datum.

exit selection
The subset of a data join containing DOM elements whose previously bound data no longer exists in the new array. Typically removed with, or first transitioned to opacity 0 before removal for a smooth exit animation.

F.

force link, attracts or repels pairs of nodes in a force simulation based on a links array. You set the target distance and strength; typical use in network/graph layouts.

force simulation, runs an iterative physics engine that repositions nodes by applying registered forces on each tick loop step until the system reaches a low energy equilibrium. Forces include charge force, collision force, force link, and centering forces.

force directed graph
A network visualization driven by a force simulation where nodes repel one another (charge) and edges pull connected nodes together (link force), producing a layout that reveals cluster structure organically.

format specifier
The mini language string passed to or that describes how a number or date should be rendered as text. Consult the current d3 format and d3 time format documentation for the full specifier syntax.

G.

general update pattern
The idiomatic D3 workflow for keeping the DOM in sync with changing data: (1) bind new data with, (2) handle entering elements, (3) handle exiting elements, (4) update surviving elements. encapsulates all three phases in a single call.

gridline
A visual reference line drawn across the plot area at each tick position. In D3, gridlines are usually produced by calling an axis generator with and then styling the resulting elements to be light and behind the data marks.

H.

hierarchy, converts a nested JavaScript object (parent children tree) into a D3 node hierarchy with computed depth, height, parent, children, and value properties. Required input to treemap, pack layout, tree layout, and other hierarchical layouts.

I.

inner radius
The distance from the arc center to its inner edge; set to for a full pie wedge, greater than for a donut chart. Configured on an arc generator via.

interpolation
The process of computing intermediate values between two endpoints as a parameter t sweeps from 0 to 1. D3 provides interpolators for numbers, colors, strings, objects, and arrays. Transitions apply interpolation frame by frame to animate attributes smoothly.

J.

join, a high level method (added in D3 v5) that executes the full data join in one call. You pass a tag name or callback for the enter phase and optionally callbacks for update and exit, replacing the explicit / pattern.

K.

key function
An optional second argument to, a function that returns a string identifier for each datum and each existing DOM element. When provided, D3 uses these keys (rather than array index) to match data to elements, enabling object constancy.

L.

linear scale, maps a continuous numeric domain to a continuous numeric (or color) range with a proportional (linear) relationship. The most common scale; the foundation of most quantitative axes. Example.

line generator, produces an SVG path d string representing a polyline or curve connecting a series of data points. Configured with x and y accessors and an optional curve interpolator. Call it on an array of data to get the path string; assign to a element's d attribute.

link (shape)
/, shape generators that draw a smooth cubic Bezier curve between a source point and a target point, used to connect nodes in tree and network diagrams.

log scale, maps a continuous positive (or negative) numeric domain to a range using a logarithmic transform. Useful when data spans several orders of magnitude. The domain must not cross zero; base defaults to 10 but is configurable.

M.

margin convention
The standard D3 boilerplate that defines a margin object  and computes and innerHeight. A element is then translated by so that scales and axes can be expressed in inner coordinates while padding remains outside.

merge, combines the enter and update selections into a single selection so that subsequent operations (e.g., setting attributes) apply to both new and surviving elements. Implicit in.

N.

node (force simulation)
A plain JavaScript object in the nodes array passed to. The simulation mutates each node in place, adding x, y, vx, vy (velocity), fx, fy (fixed position) properties over successive tick steps.

null datum
A datum value of null or undefined in a data array. Shape generators with a defined accessor can detect and skip null data to draw gaps; scales handle nulls differently per type, so always test your data for gaps.

O.

object constancy
The visual principle that a specific data item should be represented by the same DOM element across data updates, enabling smooth animated transitions as values change. Achieved in D3 by providing a key function to the data join so elements are matched by identity rather than array index.

ordinal scale, maps a discrete set of input values (strings or any type) to a discrete set of output values (often colors or symbols). Unlike band scale, it does not compute width or position; it simply looks up the corresponding output for each input.

outer radius
The distance from the arc center to its outer edge. Configured on an arc generator via.

P.

pack layout, a hierarchy layout that positions circles to represent leaf node values, packing them tightly inside enclosing parent circles. The resulting x, y, and r properties on each node are used to draw the circles.

path d attribute
The d attribute on an SVG element, a string of move/line/curve/arc commands (e.g., ) that define the shape. D3 shape generators produce these strings so you never write raw path data by hand.

pie generator, converts a flat array of numeric values into an array of arc descriptor objects, each carrying startAngle and endAngle (in radians) plus the original datum. Pass these descriptors to an arc generator to draw a pie or donut chart.

point scale, similar to band scale but positions discrete values at evenly spaced points (with zero bandwidth) rather than bands. Useful for dot plots and axes that should align marks to specific positions.

power scale, maps a continuous domain to a range via a power law transform. is a convenience alias with exponent 0.5, useful for scaling circle areas (area ∝ radius²).

prefers reduced motion
A CSS media query  that signals the user has requested minimal animation. D3 charts should respect it by setting transition durations to near zero or skipping transitions entirely when the media query matches, improving accessibility.

Q.

quadtree, a 2 D spatial index that recursively partitions a plane into four quadrants. Used internally by charge force for efficient n body approximation (Barnes Hut), and available directly for fast nearest neighbor and region queries on point sets.

R.

range
The output space of a scale, the set of values it produces. For continuous scales, expressed as in pixel space. For color scales, expressed as color strings or a color interpolator. The domain to range mapping is the core job of every scale.

reusable chart pattern
A convention (popularized by Mike Bostock) in which a chart is encapsulated as a closure based function with getter/setter methods, allowing configuration like before calling it on a selection. Promotes code reuse without a heavy framework.

ResizeObserver
A browser API that fires a callback whenever a DOM element's size changes. In D3, you attach a ResizeObserver to the chart container and re render or rescale the visualization responsively, replacing the older window.resize event pattern which doesn't catch container only resizes.

S.

scale
A function that maps values from an input domain to an output range. Scales are the central abstraction that converts raw data values into visual properties (pixel positions, colors, sizes). D3 provides continuous, sequential, diverging, quantize, quantile, threshold, ordinal, band, and point scales.

selection
The object returned by, a wrapper around one or more DOM elements that exposes chainable methods for reading and writing attributes, styles, text, event handlers, and data. The foundational building block of every D3 interaction.

selectAll, like selection but matches all elements in the document that satisfy the selector, returning a multi element selection. Most data join patterns start with to establish the set of elements to reconcile with data.

sequential scale, maps a continuous numeric domain to a continuous color (or other) output via a color interpolator such as d3.interpolateViridis. Simpler than building a linear scale with a color range when a smooth color gradient is needed.

shape generator
Any D3 function that produces SVG path data from data arrays: line generator, area generator, arc generator, link generators, symbol, and stack. They separate path computation from DOM manipulation.

stack, takes a tabular dataset and computes stacked baseline/top line values for each series so that stacked bar charts and stacked area charts can be drawn. Returns an array of series, each an array of pairs. Configure with and an optional offset and order.

symbol, generates SVG path data for small categorical markers (circle, cross, diamond, square, star, triangle, wye). Use it to differentiate data series in scatter plots. Configure size (in square pixels) and type via accessor functions.

T.

threshold scale, maps a continuous input domain to a discrete set of output values based on explicit breakpoints. Values below the first threshold map to the first output; values between thresholds map to successive outputs. Useful for choropleth maps with manual class breaks.

tick
A mark on an axis at a specific data value, comprising a short line and a label. The axis generator computes tick positions from the scale; you control count or explicit values with or.

tick format
A formatting function applied to each tick label by the axis generator, set via. Typically built with for numbers or for dates.

tick loop
The internal event loop of a force simulation. On each tick, the simulation applies all registered forces, updates node positions, and emits a tick event. You listen with and redraw elements inside the callback. The simulation cools over time (controlled by alpha) until it stops.

time scale, maps a continuous domain of JavaScript Date objects to a continuous numeric (or color) range. Handles calendar time including daylight saving transitions. is the UTC based variant.

tooltip
A small overlay (HTML or SVG ) that appears near the cursor to show details about the hovered datum. Common D3 pattern: position an absolutely placed div using d3.pointer coordinates on mousemove, show datum fields inside it, hide it on mouseleave.

transition, creates an animated change from the current state of selected elements to new attribute/style values. Transitions interpolate values over a set duration and easing curve; concurrent transitions on the same element are automatically cancelled and replaced.

tree layout, assigns x and y coordinates to nodes in a hierarchy to produce a tidy node link tree diagram. is a variant that aligns all leaf nodes at the same depth.

treemap, a hierarchy layout that recursively subdivides a rectangle proportionally to node values, producing nested rectangular tiles. Tiling strategies (e.g., d3.treemapSquarify) control the shape of individual cells.

tween
A function factory used in or to define custom per frame interpolation. The factory runs once at transition start (capturing initial state); the returned function is called each frame with t in 0, 1.

U.

update selection
The set of DOM elements that already exist and have been matched to new data during a data join. These elements retain their data binding with updated values and are the primary target for setting new attributes or initiating transitions on existing marks.

V.

viewBox
An SVG attribute  that defines the coordinate system and aspect ratio of the SVG canvas independent of its rendered pixel dimensions. Setting viewBox enables responsive SVG scaling: the browser stretches or shrinks the graphic while preserving proportions.

Z.

zoom, an interactive behavior that responds to wheel events, pinch gestures, and drag to apply a pan and zoom transform to a selection. The zoom state is a d3.zoomTransform with x, y, and k (scale) properties; use to adjust a scale to the zoomed view and redraw.

zoom transform
The object maintained by the zoom behavior representing the current translation and scale factor. Apply it to an SVG group with, or use it to recompute axis scales so that axis ticks remain readable at any zoom level.

Dictionary compiled from established D3 documentation and community practice. API details, module boundaries, and version specifics evolve, always verify against the official D3 GitHub repository and changelog for the version you are targeting.
