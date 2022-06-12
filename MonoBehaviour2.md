I want to use Overrides and Properties with my components

MonoBehaviour2 has overridable Methods for all the things MonoBehaviour has, plus it implements INotifyPropertyChanged.

`

    /// <summary> I want to use Overrides and Properties </summary>
	public class MonoBehaviour2 : MonoBehaviour, INotifyPropertyChanged
	{
		[HideInInspector]
		[SerializeField]
		[SerializeProperty(nameof(Id))]
		private string _id;
		public string Id
		{
			get => _id;
			set => SetProperty(ref _id, value);
		}

		public event PropertyChangedEventHandler PropertyChanged;

		/// <returns> true if property was changed </returns>
		protected bool SetProperty<T>(ref T storage, T value, [CallerMemberName] string propertyName = null)
		{
			if (Equals(storage, value))
				return false;

			storage = value;
			OnPropertyChanged(propertyName);
			return true;
		}

		protected virtual void OnPropertyChanged([CallerMemberName] string propertyName = null)
		{
			PropertyChanged?.Invoke(this, new PropertyChangedEventArgs(propertyName));
		}
    }

`