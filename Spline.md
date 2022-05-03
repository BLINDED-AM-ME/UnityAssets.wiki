![image](https://user-images.githubusercontent.com/3331366/166167134-e02ecdef-f70f-4647-a58b-6231abafdcde.png)

```
public class Spline : PathMatricesComponent
{
	public Mesh   segmentMesh;
		
	public void GenerateMesh(CancellationToken cancellationToken = default)
}
```

The segmentMesh is repeated along the Path forward facing.

1. Put the Spline Component on an Gameobject
2. Make a path with its children
3. Select the segmentMesh
4. Click the Generate Mesh Button in the Inspector;