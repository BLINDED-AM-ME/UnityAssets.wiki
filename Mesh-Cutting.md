
![image](https://user-images.githubusercontent.com/3331366/166165686-7fd27295-b658-4168-b06e-8066d278ad1d.png)

```
using BLINDED_AM_ME.Extensions;

Mesh mesh;
Plane blade;

// Cut
Tuple<Mesh, Mesh> pieces = mesh.Cut(blade);
// or
Tuple<Mesh, Mesh> pieces = MeshExtensions.Cut(mesh, blade);
```


