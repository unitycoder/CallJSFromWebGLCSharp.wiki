    [DllImport("__internal")] -> [DllImport("__Internal")]
    GetAccessToken() returns the object type, but the jslib function can basically only return numbers (including pointers) and strings.
    So if you convert it to a JSON string and return it, the function caller will convert it from JSON to an object.
    If you want to return a string, you need to convert it to a pointer and then return it.
    PrintSomething() it is passed as an argument instead of a string. Therefore, you need to convert the pointer to a string.

https://forum.unity.com/threads/cant-implement-jslib-functions-in-webgl-project-crash-occurs-on-build.1098142/#post-7072354

How do I share a struct or class between C# and jslib?
https://forum.unity.com/threads/how-do-i-share-a-struct-or-class-between-c-and-jslib.1118695/#post-7194355