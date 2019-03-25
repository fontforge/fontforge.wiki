Same story as the current GDK backend, only implemented on top of GTK, instead of on GDK.

Benefits:
* Easier access to things like clipboard support
* (hopefully) subject to less flux than GDK (just look at GDK4...)
* Actual Wayland support, which requires CSD (and GTK will handle that)
* Integration to do things like slowly transition to have GTK windows? Although there was also that GTK bridge idea

Drawbacks:
* Less of a 1:1 mapping, GTK is much more abstract
* Drawing is going to be a pain, I see two solutions:
  * Fix everywhere that FF draws outside of expose/draw events to occur in the expose event (lots of work)
  * Make GDraw render to an off-screen surface, just blit that on expose (+request expose when detected as being outside of a paint cycle) instead (effectively triple buffering)

Analysis:
* Feasible. I forgot that I already use offscreen windows for child windows under GDK3. So always painting to an offscreen buffer should be fine. https://gist.github.com/jtanx/01f8bf19addeed79be1ff2cac86748d1

Render model:
* Custom widget based off the GdkLayout widget.
* It maintains an offscreen buffer that is created whenever the 'draw' signal is invoked.
* On a draw call, it:
  1. Cleans up any old cairo context, if present
  2. Checks to see if it has an offscreen buffer, and that it's of the right size
  3. If not, the buffer is recreated to the right size
  4. Invokes the expose handler for any dirty regions that were marked by GDrawRequestExpose, or for the whole surface if the buffer had to be (re)created
  5. Blits the surface to the cairo context provided by the draw handler 
* To support drawing at arbitrary times, the widget allows for a cairo context to be created/returned. If the offscreen surface hasn't been created, then no context is returned, and no drawing is possible. If the surface has been created, a cairo context is created and returned on it. In this case, a redraw of the entire widget is queued.

This *should* be enough to support GDraw. However, there are a few points of concern:
* There's triple/quadruple buffering going on here; not sure how badly this will affect performance
* We don't actually track the area that has changed whenever the cairo context is just obtained outside of a draw cycle, so we have to redraw the whole widget. Probably not too bad, since this should just be copying the whole buffer across, but still something to keep in mind
