# Wayland-Swell
Releases

https://forum.cockos.com/showthread.php?t=305832

Here you can download latest release for Wayland-Swell

1. Extract
2. `sudo cp libSwell.so /usr/lib/REAPER/libSwell.so`
3. Optional ReaImGui support: `cp reaper_imgui-x86_64.so ~/.config/REAPER/UserPlugins/`

Starting from **BUILD 20261130-1**:<br>
Missing dependencies are printed in terminal, if they are not met Reaper will start in X11 mode otherwise in Wayland mode.<br>
Dependencies need to be manually installed!<br>
Current backend is also printed in terminal: `SWELL: Selected wayland backend`
