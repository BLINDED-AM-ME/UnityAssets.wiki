For a lot of things, I need a Path. I can add or get Vector3 or Matrix4X4.    
This Object will Update every time a value is added, removed, or replaced.

`

	/// <summary> Matrices contain origin, rotation, and scale </summary>
	public class Path : NotifyList<Matrix4x4>, IList<Vector3>
	{
		public float GetTotalDistance(bool isCircuit)

		public Vector3 GetPoint(float distance, bool isSmooth, bool isCircuit)

		public Matrix4x4 GetMatrix(float distance, bool isSmooth, bool isCircuit)

		public Matrix4x4 GetMatrixRaw(float distance, bool isSmooth, bool isCircuit)
		

`