>[!NOTE]
> The following about calling OpenGL functions on Windows
> 1. `wglGetProcAddress` returns a context specific address
> 2. `dllimport` functions are implemented using indirect function pointers
>    https://web.archive.org/web/20080321171626/http://blogs.msdn.com/oldnewthing/archive/2006/07/20/672695.aspx
>    https://web.archive.org/web/20071016185327/http://blogs.msdn.com/oldnewthing/archive/2006/07/27/680250.aspx

Therefore one layer of indirection can be avoided by calling `wglGetProcAddress` functions instead
```mermaid
flowchart TD
    A["call [glDrawElements]"] --> B["opengl32.dll thunk"]
    B --> C["GL driver thunk"]
    C --> D["GL driver implementation"]

    E["call [_glDrawElements]"] --> C

    style E fill:#d1fae5,stroke:#059669
```