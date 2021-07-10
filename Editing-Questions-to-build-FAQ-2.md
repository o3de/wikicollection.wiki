> Channel: sig-build
>
> Q: I created a .lua file in the project with an external editor but it won't see to let me set it in the component
>
> A: Normally all it takes is putting a "well formed" lua file into (Project)/Assets and then having it compile successfully
>    make sure it has the minimal boilerplate, empty lua files will fail in AP and won't be assignable this causes it to 
>    compile in the AP into a '.luac' compiled file. Which is then assignable. Example:
> ```
> local helloworld = {}
> return helloworld
> ```

> Channel: general
>
> Q: How can I make the camera controls more responsive?
>
> A: Change the cvar for look smoothness to 8 like such: "ed_cameraSystemLookSmoothness 8" 