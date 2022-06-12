I wanted a list with events for when items are added or removed    
I also made this [Serializable] for Unity (Saved to the Scene when in a component)

ObservableCollection is confusing and sucks

`

    /// <summary> List with events </summary>
    /// <remarks> Because ObservableCollection does not give the items when Clear() is called </remarks>
    [Serializable]
    public class NotifyList<T> : NotifyList, IList<T>, IList, INotifyCollectionChanged, ISerializationCallbackReceiver
    {
        public event ItemEventHandler<T> ItemAdded;

        public event ItemEventHandler<T> ItemRemoved;

        public event NotifyCollectionChangedEventHandler CollectionChanged;

`