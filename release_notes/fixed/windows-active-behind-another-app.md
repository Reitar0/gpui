gpui_platform_windows: Report a window as active only once it is in the
foreground. When Windows denied `Window::activate_window`,
`Window::is_window_active` was true and `Window::request_attention` did
nothing, although another app kept the keyboard focus.
