It's the latest thing. Get alerts when a Property changes.

`

	public class DataModel : INotifyPropertyChanged
	{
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