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