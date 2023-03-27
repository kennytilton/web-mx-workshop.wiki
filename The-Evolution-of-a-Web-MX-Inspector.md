Our first workshop will produce a series of tagged commits evolving a live inspector for Web/MX apps. We will use the [Web/MX Quickstart](https://kennytilton.github.io/web-mx-quickstart/#/) as our target, so we have something to inspect.

### The drill
I will:
* work for a day or so, commenting heavily;
* reach some milestone;
* rebase commits made during the day so one commit has everything;
* tag that commit with a helpful name for the milestone; and
* push.

Folks can then `git diff` before and after to see the work side-by-side.

And now on to the first tag.

### Tag Zero: qs-cleanup-with-css-inlined
Our first tag will not actually tackle the inspector. We just wanted to get the ball rolling, and cleaning up the Quickstart main controller was a ripe target. It happens also to demonstrate the easy refactoring possible when widgets handle state communication themselves. So on with the cleanup.

The Web/MX Quickstart (QS) was never meant to be anything other than a throwaway; we just needed it to present the dozen or so QS lessons. No serious evolution was anticipated, so it is a bit of a mess.

Aside from that, one cleanup we have in mind is getting copious in-line CSS out of the way.

Ergo, two main goals to get the source mess under control:
1. move in-line CSS literals into CLJS functions, in part to get them out of the way, but also to start a conversation about separate CSS not necessarily being effective. For one, that totally breaks the co-location win. For another, Web/MX supports dynamic `:style` formulas, which cannot live in .css files, so CSS will end up partly in formulas and partly in CSS files, combined by HTML `class` attributes. CLJS functional composition is more powerful and predictable than CSS class manipulation, so unless we are doing CSS animations, we will stay away from class-based CSS authoring. Over time. We have some classes now and can leave them until we really dive into CLJS->CSS; and
2. just break out code into functions. Note that in some cases this will be HTML chunks, and in others individual cell formulas.

### Changes made
* Break out the router starter as separate function 'qs-router-starter', and
* ... break out the app-wide key handler (for lesson navigation) as `qs-keydown-handler`.
* Move most CSS into functions in core/style.cljs.
* DRY a reusable 'text-block' component for sequences of text paragraphs.
* Break out the toolbar and right-side entire lesson display into componentsin a new core.widget NS.
* Move the glossary display logic into the core.glossary NS.
* Move the global lessons array hardcode into the lessons NS.

