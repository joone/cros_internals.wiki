Note: these changes may not be applicable for upstream and have not been reviewed.

## Getting key events in content_shell
### Stack trace
```
#0 0x000002bf79ac base::debug::StackTrace::StackTrace()
#1 0x00000286c156 content::RenderWidgetHostViewEventHandler::OnKeyEvent()
#2 0x0000033f1a3f ui::EventHandler::OnEvent()
#3 0x0000033f153e ui::EventDispatcher::ProcessEvent()
#4 0x0000033f136c ui::EventDispatcherDelegate::DispatchEvent()
#5 0x000003bef82e ui::EventProcessor::OnEventFromSource()
#6 0x000003bf40f9 aura::WindowTreeHost::DispatchKeyEventPostIME()
#7 0x000003be5c63 ui::InputMethodBase::DispatchKeyEventPostIME()
#8 0x000003bf5bf5 ui::InputMethodMinimal::DispatchKeyEvent()
#9 0x000003bede55 aura::WindowEventDispatcher::PreDispatchEvent()
#10 0x0000033f1314 ui::EventDispatcherDelegate::DispatchEvent()
#11 0x000003bef82e ui::EventProcessor::OnEventFromSource()
#12 0x000003be515c ui::EventSource::SendEventToSinkFromRewriter()
#13 0x000003bf6bee aura::WindowTreeHostPlatform::DispatchEvent()
#14 0x0000033f3e88 ui::DispatchEventFromNativeUiEvent()
#15 0x00000176078b ui::DrmWindowHost::DispatchEvent()
#16 0x00000176082d ui::DrmWindowHost::DispatchEvent()
#17 0x0000033e84c3 ui::PlatformEventSource::DispatchEvent()
#18 0x000003430e44 ui::KeyboardEvdev::DispatchKey()
#19 0x000003425532 ui::EventFactoryEvdev::DispatchKeyEvent()
#20 0x000002b86a29 base::debug::TaskAnnotator::RunTask()
#21 0x000002b85c12 base::MessageLoop::RunTask()
#22 0x000002b860d7 base::MessageLoop::DoWork()
#23 0x000002c084b9 base::MessagePumpLibevent::Run()
#24 0x000002b9eb75 base::RunLoop::Run()
#25 0x00000246c924 content::BrowserMainLoop::MainMessageLoopRun()
#26 0x00000246c6e3 content::BrowserMainLoop::RunMainMessageLoopParts()
#27 0x00000246ef32 content::BrowserMainRunnerImpl::Run()
#28 0x000002b4b9b3 ShellBrowserMain()
#29 0x000002b14fbf content::ShellMainDelegate::RunProcess()
#30 0x0000023a6bae content::ContentMainRunnerImpl::Run()
#31 0x000003dd116b service_manager::Main()
#32 0x000001a7bb51 content::ContentMain()
#33 0x00000127a14b main
```

```
void RenderWidgetHostViewEventHandler::OnKeyEvent(ui::KeyEvent* event) {
  TRACE_EVENT0("input", "RenderWidgetHostViewBase::OnKeyEvent");

  if (NeedsInputGrab(popup_child_host_view_)) {
    popup_child_event_handler_->OnKeyEvent(event);
    if (event->handled())
      return;
  }

  bool mark_event_as_handled = true;
  // We need to handle the Escape key for Pepper Flash.
  if (host_view_->is_fullscreen() && event->key_code() == ui::VKEY_ESCAPE) {
    // Focus the window we were created from.
    if (host_tracker_.get() && !host_tracker_->windows().empty()) {
      aura::Window* host = *(host_tracker_->windows().begin());
      aura::client::FocusClient* client = aura::client::GetFocusClient(host);
      if (client) {
        // Calling host->Focus() may delete |this|. We create a local observer
        // for that. In that case we exit without further access to any members.
        auto local_tracker = std::move(host_tracker_);
        local_tracker->Add(window_);
        host->Focus();
        if (!local_tracker->Contains(window_)) {
          event->SetHandled();
          return;
        }
      }   
    }   
    delegate_->Shutdown();
    host_tracker_.reset();
  } else {
```
## URL handling
```
TEST_F(NetErrorTabHelperTest, DownloadPageLater) {
  GURL url("http://somewhere:123/");
  LoadURL(url, false /*succeeded*/);
  tab_helper()->OnDownloadPageLater();
  EXPECT_EQ(url, tab_helper()->download_page_later_url());
  EXPECT_EQ(1, tab_helper()->times_download_page_later_invoked());
}
```

## Go back
```
void Shell::MouseRightButtonDown() {
  web_contents_->GetController().GoBack();
}
```