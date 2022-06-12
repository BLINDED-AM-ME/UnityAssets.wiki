I need to get when a GameObject moves or when Children are added or removed from it.  
I made a watcher Component with events to alert subscribers   
Note: Subscribe in OnEnable() and Unsubscribe in OnDisable()

What da fuq UNITY?

`

    [ExecuteInEditMode]
    public class NotifyTransform : MonoBehaviour2

    // I need a F**king List
    var _currentChildren = new List<Transform>(transform.childCount);
    foreach (Transform child in transform)
        _currentChildren.Add(child);

    // Da Fuq is this?
    if (transform.hasChanged)
    {
        transform.hasChanged = false;

        Position = transform.position;
        Rotation = transform.rotation;
    }

`

Working Outside of unity has Spoiled Me.