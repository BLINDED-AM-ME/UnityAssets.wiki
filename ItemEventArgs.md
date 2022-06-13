All events should be able to be cast as an EventHandler which is    

public delegate void EventHandler(object sender, EventArgs e);

`

    public class ItemEventArgs : EventArgs
    {
        public object Item { get; set; }

        public ItemEventArgs(object item)
        {
            Item = item;
        }
    }

    public class ItemEventArgs<T> : ItemEventArgs
    {
        public new T Item
        {
            get => (T)base.Item;
            set => base.Item = value;
        }

        public ItemEventArgs(T item) : base(item) { }
    }

    public delegate void ItemEventHandler(object sender, ItemEventArgs args);
    public delegate void ItemEventHandler<T>(object sender, ItemEventArgs<T> args);

`