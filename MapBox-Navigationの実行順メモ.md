# 実行順
1. Activity.onCreate started
    1. MapView()
    1. scalebar. and compass. are updateSetting()
    1. routeLineApi is initialize
    1. routeLineView is initialize
1. initializeMapComponents is completed. (in Activity.onCreated.)
1. Activity.onCreate finished
1. lifecycle onCreate started
1. lifecycle onCreate is finished
1. lifecycle onResume is started
1. LifecycleOwner onCreate
1. LifecycleOwner onStart
1. navigationObserver onAttached is called
1. navigationObserver onAttached is finished
1. lifecycle onResume is completed
1. locationObserver onNewLocationMatcherResult is called.
1. locationObserver onNewLocationMatcherResult is completed.



# 実際のログ
```
2025-05-25 00:56:34.927 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  Activity onCreate is started.
2025-05-25 00:56:35.033 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  initializeMapComponents is completed. (in Activity.onCreated.)
2025-05-25 00:56:35.033 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  Activity onCreate is completed.
2025-05-25 00:56:35.036 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  lifecycle onCreate is started.
2025-05-25 00:56:35.036 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  lifecycle onCreate is completed.
2025-05-25 00:56:35.045 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  lifecycle onResume is started.
2025-05-25 00:56:35.045 19024-19024 Mapbox                  com.lunaskyhy.harukaroute            I  [nav-sdk]: [CarAppLifecycleOwner] LifecycleOwner (com.lunaskyhy.harukaroute.MainActivity@d9844d7) onCreate
2025-05-25 00:56:35.130 19024-19024 Mapbox                  com.lunaskyhy.harukaroute            I  [nav-sdk]: [CarAppLifecycleOwner] LifecycleOwner (com.lunaskyhy.harukaroute.MainActivity@d9844d7) onStart
2025-05-25 00:56:35.130 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  navigationObserver onAttached is called.
2025-05-25 00:56:35.143 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  navigationObserver onAttached is completed.
2025-05-25 00:56:35.143 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  lifecycle onResume is completed.
2025-05-25 00:56:35.167 19024-19148 Mapbox                  com.lunaskyhy.harukaroute            I  [LifecycleUtils]: Task: TaskInfo{userId=0 taskId=7454 effectiveUid=10386 displayId=0 isRunning=true baseIntent=Intent { act=android.intent.action.MAIN cat=[android.intent.category.LAUNCHER] flg=0x10000000 cmp=com.lunaskyhy.harukaroute/.MainActivity } baseActivity=ComponentInfo{com.lunaskyhy.harukaroute/com.lunaskyhy.harukaroute.MainActivity} topActivity=ComponentInfo{com.lunaskyhy.harukaroute/com.lunaskyhy.harukaroute.MainActivity} origActivity=null realActivity=ComponentInfo{com.lunaskyhy.harukaroute/com.lunaskyhy.harukaroute.MainActivity} numActivities=1 lastActiveTime=611719352 supportsMultiWindow=true resizeMode=1 isResizeable=true minWidth=-1 minHeight=-1 defaultMinSize=220 token=WCT{android.window.IWindowContainerToken$Stub$Proxy@862f336} topActivityType=1 pictureInPictureParams=null shouldDockBigOverlays=false launchIntoPipHostTaskId=-1 lastParentTaskIdBeforePip=-1 displayCutoutSafeInsets=Rect(0, 0 - 0, 0) topActivityInfo=ActivityInfo{a003237 com.lunaskyhy.harukaroute.MainActivity} launchCookies=[] positionInParent=Point(0, 0) parentTaskId=-1 isFocused=true isVisible=true isVisibleRequested=true isTopActivityNoDisplay=false isSleeping=false locusId=null displayAreaFeatureId=1 isTopActivityTransparent=false isActivityStackTransparent=false lastNonFullscreenBounds=Rect(276, 694 - 804, 1774) capturedLink=null capturedLinkTimestamp=0 requestedVisibleTypes=-9 topActivityRequestOpenInBrowserEducationTimestamp=0 appCompatTaskInfo=AppCompatTaskInfo { topActivityInSizeCompat=false eligibleForLetterboxEducation= false isLetterboxEducationEnabled= false isLetterboxDoubleTapEnabled= false eligibleForUserAspectRatioButton= false topActivityBoundsLetterboxed= false isFromLetterboxDoubleTap= false topActivityLetterboxVerticalPosition= -1 topActivityLetterboxHorizontalPosition= -1 topActivityLetterboxWidth=-1 topActivityLetterboxHeight=-1 topActivityLetterboxAppWidth=-1 topActivityLetterboxAppHeight=-1 isUserFullscreenOverrideEnabled=false isSystemFullscreenOverrideEnabled=false hasMinAspectRatioOverride=false topActivityLetterboxBounds=null cameraCompatTaskInfo=CameraCompatTaskInfo { freeformCameraCompatMode=inactive}} topActivityMainWindowFrame=null}
2025-05-25 00:56:35.281  1725-5843  CoreBackPreview         system_server                        D  Window{b1656e4 u0 com.lunaskyhy.harukaroute/com.lunaskyhy.harukaroute.MainActivity}: Setting back callback OnBackInvokedCallbackInfo{mCallback=android.window.IOnBackInvokedCallback$Stub$Proxy@86afdbd, mPriority=0, mIsAnimationCallback=false, mOverrideBehavior=0}
2025-05-25 00:56:35.397  1725-1789  ActivityTaskManager     system_server                        I  Displayed com.lunaskyhy.harukaroute/.MainActivity for user 0: +1s271ms
2025-05-25 00:56:35.431 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  locationObserver onNewLocationMatcherResult is called.
2025-05-25 00:56:35.436 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  locationObserver onNewLocationMatcherResult is completed.
2025-05-25 00:56:36.446 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  locationObserver onNewLocationMatcherResult is called.
2025-05-25 00:56:36.454 19024-19024 MainActivity            com.lunaskyhy.harukaroute            D  locationObserver onNewLocationMatcherResult is completed.
```