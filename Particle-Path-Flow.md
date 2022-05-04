![image](https://user-images.githubusercontent.com/3331366/166599006-31ff2ad9-f07c-4459-af5b-375cb9b1bd93.png)

```
[ExecuteInEditMode]
[RequireComponent(typeof(ParticleSystem))]
public class ParticlePathFlow : MonoBehaviour 
{
	public PathMatricesComponent Path;
	public bool hasRandomStartingPoints = false;

	[Range(0.0f, 5.0f)]
	public float pathWidth = 0.0f;
}
```
This component will edit particle positions to follow a path depending on their speed and lifetimes.
