# Workshop: The Web/MX Quickstart Code Cleanup
The Web/MX Quickstart (QS) was never meant to be anything other than a throwaway; it just had to present the dozen or so QS lessons. No serious evolution was anticipated. So it is an unapproachable mess.

## The Plan
Two huge goals to get the source mess under control:
1. move in-line CSS literals into CLJS functions, in part to get them out of the way, but also to start a conversation about separate CSS not necessarily being effective. For one, that totally breaks the co-location win. For another, Web/MX supports dynamic `:style` formulas, which cannot live in .css files, so CSS will end up partly in formulas and partly in CSS files, combined by HTML `class` attributes. CLJS functional composition is more powerful and predictable than CSS class manipulation, so unless we are doing CSS animations, we will stay away from class-based CSS authoring. Over time. We have some classes now and can leave them until we really dive into CLJS->CSS; and
2. just break out code into functions. Note that in some cases this will be HTML chunks, and in others individual cell formulas.

We will commit as we go, with verbose comments explaining what was done, and tag those commits daily or so, at meaningful milestones.