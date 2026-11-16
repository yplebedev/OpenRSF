# OpenRSF
Documentation, tools &amp; downloads related to OpenRSF; a framework for ReShade developers and users. No more confusing, painful dependencies, less boilerplate.


# Abandonware-ish notice
WARNING: No support is guaranteed. Feel free to find me on discord to ask my about anything, though.

# Aknowledgements/Credits
Big thank you for the HDR Den community for letting me use their code for HDR support.
[SimpleHDRShaders](https://github.com/MaxG2D/ReshadeSimpleHDRShaders) source for most of the code,
Which in turn contains code from [Lilium's HDR Shaders](https://github.com/EndlesslyFlowering/ReShade_HDR_shaders)
And also [Pumbo's AutoHDR](https://github.com/Filoppi/PumboAutoHDR)

# The gist
The ORSF consists of two segments:

1. Header:
        A header is provided by maintainers. It will store standardized load OPs, and functions deemed useful by the majority (eg, uv2view). The header must not contain user-friendly ways to write to textures or any other way to break compatibility.
        
2. Implementation:
        An .FX shader that generates and writes to all the relevant textures. Developed and optimized only by the community.
        

The user must *only* include the *Header*, but implementations may create their own headers, too. This is intentionally unstandardized.

Implementations may be one of three types; official, where the creator intentionally implements the standard, in a different branch or otherwise, unofficial, where they give permission for maintainers to modify their code, and the safest licence-wise, the adapter, that acts as a translation later. The performance and applicability reduces with each level.

# Contributing:
There are a few ways one may help the project. You may clean up the wiki, give general feedback or write code, for the implementations or otherwise. You may join my [discord server](https://discord.gg/KUX5xREHdw) to communicate with me directly.
