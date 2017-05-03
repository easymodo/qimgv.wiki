I've recently switched to embedded mpv window for video playback.

The main reason for this was general unreliability of Qt Multimedia. I've tested it on different configurations and in many cases it either failed to find codecs or had some other issues. 

Mpv on the other hand does not have this problems at all, is very easy to use inside QWidgets, and suports seamless video looping (which doesn't seem possible with qt's framework).

In addition the downside of including Qt Multimedia is a huge performance hit on application loading. Here's a little 
startup time comparison:

_________________________________

**time ./qimgv_multimedia**

_real    0m0.378s_

_user    0m0.123s_

_sys     0m0.040s_

_________________________________

**time ./qimgv_mpv** 

_real    0m0.234s_

_user    0m0.203s_

_sys     0m0.023s_

_________________________________

**time ./qimgv_nomultimedia**

_real    0m0.121s_

_user    0m0.080s_

_sys     0m0.030s_

_________________________________

Whereas I could live with ~200ms, at 300+ it just feels too slow.

Due to the fact that mpv still almost doubles load time I will possibly provide both qimgv variants in future (with mpv support and without).