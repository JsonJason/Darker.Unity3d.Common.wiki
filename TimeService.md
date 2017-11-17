Time Service
=============

Time management is a big part of unity.

For the most part you don't really have to think about it, unity does a good job of wrapping a lot of complexity for you. 
Though relying directly on `UnityEngine.Time` as a singleton does make some things hard to test. especially when doing anything like movement or rotation where you are using `Time.deltaTime` in your calculations to make them framerate independent. 

There is also the case where sometimes you might want to handle management of time to another service like [Chronos](https://www.assetstore.unity3d.com/en/#!/content/31225). In that case having to change all of your references throughout your project can be problematic.

the `ITimeService` simply wraps all of that in the case you want to deal with those problems later. functionally you don't use it any differently really:

```cs

public class Example : MonoBehaviour
{
   public float Speed = 5;

   void Start(){
        _time = UnityTimeService.Instance;
   }
   
   void Update()
   {
     transform.position += movementVector * Speed * time.Delta;
   }

   private ITimeService _time;
}
```

Though obviously there is a lot more benefit to been had if the services are injected rather than instantiated inside the script.
