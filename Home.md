Welcome to the VLADHeavyStrikePublic wiki!

**What is this repository about?**

This is the full source code to [VLAD Heavy Strike](http://www.franticsoftware.com/vlad.html), a mobile 3D shooter  I made and released in 2013.

In addition to the game source, this includes the full game pipeline (engine, editor, and tools), which I developed from scratch on my free time, starting around January 2010.

**Why make a game engine from scratch?**

Because why not? I've been interested in game development technology for a long time, even more than playing or making games. It's no coincidence that I made my university's thesis project about a [Game Development Environment](https://docs.google.com/viewer?a=v&pid=sites&srcid=ZGVmYXVsdGRvbWFpbnxhbWluZXJlaGlvdWl8Z3g6NzQxZDllNWVlMzNkOTIzNQ). I always wanted to do it and now I can fairly say I did. However, I must say that although this has great educational and professional value, it's obviously not the most efficient way of making a game today.

**Non exhaustive list of Engine Features**

Low Level:

1. Cross platform targets (PC / iOS / Android / Windows Phone 8)
2. 3D rendering using OpenGL, GLES1.1, and DirectX11
3. Memory allocation tracking (full leak & allocation reporting)
4. 3D Math library
5. File system abstraction
6. Network socket abstraction
7. Multi-threading abstraction
8. Touch and Key input abstraction
9. FBX and PNG support through fbxsdk and libpng
10. OGG and WAV support through cricket audio
11. Event system

High Level:

1. Object Model framework, with serialization, ref. counting, weak handles, and polymorphism support
2. Entity Component System (ECS)
3. Generic entity hierarchy handling allowing to have 3D or 2D hierarchies, or both in the same tree
4. Quad-tree partitioning
5. Collision handling
6. Context stacking and switching





