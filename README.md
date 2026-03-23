# zigaudio

Totally stripped down version of zigaudio with some fixes for freestanding support.
Due to the design of the `Decoder` File support would ALWAYS be compiled, even when not used, which breaks my usecase. Hench this weird butchered version.

This has been forked from the 0.1.0 version as the main branch internally always converts samples to `f32`, which is wasted time I don't need.