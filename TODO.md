```
CGSCopyWindowsWithOptionsAndTags(CGSConnectionID, uint32_t owner, NSArray<CGSSpaceID> *spaces, uint32_t options, uint64_t setTags, uint64_t clearTags)

void CGSSetWindowDidOrderInOnNonCurrentManagedSpacesOnlyNotificationBlock(id /*block*/);

void CGSSetWindowDidOrderOutOnNonCurrentManagedSpacesNotificationBlock(id /*block*/);

void CGSResetMenuBarSystemOverrideAlphas(CGSConnectionID);

void CGSSetMenuBarSystemOverrideAlpha(CGSConnectionID, CGFloat);

void CGSSpaceResetMenuBar(CGSConnectionID, CGSSpaceID);

void CGSSetMenuBarBounds(CGSConnectionID, CGRect);

CGError CGSGetProcessMenuBarWindowList(CGSConnectionID cid, void *outPtr, int flags, void *output, int count);

void CGSSpaceSetType(CGSConnectionID, CGSSpaceID, int type);

void CGSSpaceSetCompatID(CGSConnectionID, CGSSpaceID, uint32_t compatID);

void CGSSpaceSetFrontPSN(CGSConnectionID, CGSSpaceID, CPSProcessSerNumRef);

void CGSSpaceSetValues(CGSConnectionID, CGSSpaceID, void *any);

void CGSManagedDisplaySetIsAnimating(CGSConnectionID, CGManagedDisplayID, BOOL isAnimating, CGManagedDisplayID id_again, BOOL isAnimating2);

id CGSCopyWindowsWithOptionsAndTags(int conn, unsigned owner, NSArray *spids, unsigned options, unsigned long long *setTags, unsigned long long *clearTags);

CGSSetHotKeyWithOptions == CGSSetHotKeyWithExclusion

CGSSessionSetCurrentSessionWorkspacePreferences(CGSMainConnectionID(), ["WorkspaceSwitchOnAppActivation": true]);

kCGSHotKeyZoomIn has non-0xffff flag? not sure why

kCGSVirtualDisplayCommunicatorPID
BOOL CGSServerOperationState(0xb /* kCGSCursorIsHidden*/);

CGSSetSymbolicHotKeyValue (normalKey, keyChar??, keyCode/*virtualKey*/, kCGSFlagsMaskControl /*modifiers*/)
CGSGetSymbolicHotModifierValue (modifierKey, kCGSPrimaryKeyboardDevice, flag, flag)

// 0x900000 = cmd + fn
// 0x100000 = cmd
// 0x800000 = fn
// 0x10 = right
// 0x8 = left
if (hotkey->modifiers.contains([.cmd, .fn]) && hotkey->modifiers.contains([.right, .left])) {
    [r13 setModifiers: hotkey->modifiers + [.cmd, .fn]];
} else [r13 setModifiers: hotkey->modifiers + [.fn]];

#define	NX_DEVICELCTLKEYMASK	0x00000001
#define	NX_DEVICELSHIFTKEYMASK	0x00000002
#define	NX_DEVICERSHIFTKEYMASK	0x00000004
#define	NX_DEVICELCMDKEYMASK	0x00000008
#define	NX_DEVICERCMDKEYMASK	0x00000010
#define	NX_DEVICELALTKEYMASK	0x00000020
#define	NX_DEVICERALTKEYMASK	0x00000040
#define NX_DEVICERCTLKEYMASK	0x00002000

// properties: SetsCursorInBackground, DoesPointToFocusCursorUpdate

CGSSetGestureEventSubmask(CGSMainConnectionID(), 0xffffffffffffffff);

CGSInputModifierKeyState( kCGSPrimaryKeyboardDevice, kCGSModifierShift/Control/Alternate/Command )

CGSSecondsSinceLastInputEvent(0xffffffff); // mask?

CGSPersistenceWillTerminateSession(CGSConnectionID);
CGSPersistenceWillLaunchASNsWithCompletionHandler(CGSConnectionID, CFArrayRef /*bundleidentifiers*/, void (^handler)(CFDictionaryRef));

CGSError CGSSetLoginName([NSApp contextID], CFStringRef)

CGSSetSwipeScrollDirection(CGSMainConnectionID(), swipeScrollDirection() != 0x0 ? 0x1 : 0x0);

enum
{
	kCGSWindowVousAllHotKey					= 32,	// All windows
	kCGSWindowVousFrontHotKey				= 33,	// Application windows
	kCGSWindowVousAllSlowHotKey				= 34,	// All windows slow
	kGSWindowVousFrontSlowHotKey			= 35,	// Application windows slow
	kGGSWindowVousShowDesktopHotKey			= 36,	// Desktop
	kCGSWindowVousShowDesktopSlowHotKey		= 37,	// Desktop slow
	kCGSWindowVousShowDashboardHotKey		= 62,	// Dashboard
	kCGSWindowVousShowDashboardSlowHotKey	= 63	// Dashboard slow
};

extern char CGSIsSymbolicHotKeyEnabled(int32_t key);
extern char CGSSetSymbolicHotKeyEnabled(int32_t key, unsigned char enabled);
CGSSetSymbolicHotKeyButtonValue(key, 0x1, flags, 0x20, flags, 0x20, flagsAgain?)


                    rbx = var_48 & 0xbe0000;
                    *(int32_t *)var_38 = 0x1 << r13 + 0x11;
                    *(int32_t *)var_3C = 0x1 << r13 + 0x11;
                    rcx = CGSSetSymbolicHotKeyButtonValue(r14, 0x1, var_3C, 0x20, var_38, 0x20, rbx);
                    if (rcx != 0x0) {
                            NSLog(@"%s failed(%d)", "CGSSetSymbolicHotKeyButtonValue (...)", rcx);
                    }

CGSCurrentInputPointerPosition();


typedef CGError       CGSError;
typedef long          CGSWindowCount;
typedef void *        CGSConnectionID;
typedef int           CGSWindowID;
typedef CGSWindowID*  CGSWindowIDList;
typedef CGWindowLevel CGSWindowLevel;
typedef void *CGSRegionObj;
typedef unsigned long CGSDepth;
typedef int32_t                        CGSInt32;
typedef CGSInt32 CGSRowBytes;

    io_service_t        service;
    CGSDisplayNumber    max;
    CGSDisplayID        displayIDs[8];
    CGSInitialize();

    CGSErr err = CGSGetDisplayList(8, displayIDs, &max);
    if(err != kCGSErrorSuccess)
        exit(1);
    if(max > 8)
        max = 8;

    for(i = 0; i < max; i++ ) {
        err = CGSServiceForDisplayNumber(displayIDs[i], &service);
        if(err != kCGSErrorSuccess)
            continue;
    }

CGSSetConnectionProperty(CGSMainConnectionID(), CGSMainConnectionID(), clientsMayIgnoreEventsKey, clientsMayIgnoreEvents ? kCFBooleanTrue : kCFBooleanFalse) != kCGErrorSuccess

void CGSPropertyListCreateSerializedBytes(CFPropertyListRef, data_t *, mach_msg_type_number_t *)
CFDataRef CGSPropertyListCreateSerializedData(CFPropertyListRef)

CGSError CGSPackagesEnableConnectionWindowModificationNotifications(CGSConnectionID, 0x1, 0x0, 0x0)

CGSPackagesEnableConnectionOcclusionNotifications(CGSConnectionID, 0x1, 0x0)


CGSError CGSGetInkingState(CGSConnectionID, 0x1, &boolOut);
CGSSetInkingState(CGSConnectionID, 0x1, bool);
CGSSetInkingState(CGSConnectionID, 0x0, 0x0);
CGSSetInkingState(CGSConnectionID, 0x2, 0x0);

kCGSFlagsMaskRepostedEvent = 0x40000000

CGSInitializeGamma();
BOOL CGSEventIsAppUnresponsive(CGSConnectionID, ProcessSerialNumber *)
ProcessSerialNumber psn = {0, kNoProcess};
_LSASNExtractHighAndLowParts(asn, &psn.highLongOfPSN, &psn.lowLongOfPSN);

void CGSGetKeys(KeyMap);

 CGSRegisterUpdateInformationHandler(void(^)(CFDictionaryRef))
 CGSUnregisterUpdateInformationHandler(void(^)(CFDictionaryRef))
kCGSUpdateCAFlushes, kCGSUpdateEvents, kCGSUpdateIntervals, kCGSUpdateMenuBarInterval, kCGSUpdateMirrorInterval, kCGSUpdatePreparationInterval, kCGSUpdateRenderInterval

strings: kCGSUpdateMetadata, kCGSFrameDropped

CGSSetMenuBarAutohideEnabled(CGSMainConnectionID(), kCFBooleanTrue);
CFArrayRef CGSCopySessionList();
CGSUpdateSystemActivity();
CFArrayRef CGSSessionCopyAllSessionProperties();
CFArrayRef CGSSessionCopyCurrentSessionProperties();
CGSSessionSwitchToSessionID(CGSessionID);CGSSessionSetCurrentSessionWorkspaceLaunchPath(CGSConnectionID, 0x0, 0x0);
CGSSessionSetCurrentSessionWorkspaceApplicationBindings(CGSConnectionID, CFDictionaryRef);
CGSInitialize();
CGSShieldCursor(CGSConnectionID);
CGSUnshieldCursor(CGSConnectionID);
CGSSetLocalEventsSuppressionInterval -> exactly same as CGSetLocalEventsSuppressionInterval
CGSInhibitLocalEvents(CGSConnectionID, BOOL);
CGSSessionSetCurrentSessionProperties(CFDictionaryRef)
CGSSessionIDSetSleepWindowID(CGSSessionID, CGSWindowID, CGSWindowID /*auth*/);
CGSSessionIDSetScreenLockWindowID(CGSConnectionID, CGSWindowID)

CGSSessionCreateLoginSessionID(0x1, 0x0);

CG_EXTERN CGError CGSGetSystemBackgroundWindow(CGSConnectionID, CGDirectDisplayID, CGSWindowID *);


CGSPaletteRef palette;
CGSDeviceColor color; // CGFloats: .red, .green, .blue
CGSPaletteRef CGSPaletteCreateDefaultColorPalette();
void CGSPaletteSetColorAtIndex(CGSPaletteRef, CGSDeviceColor, int);
void CGSSetDisplayPalette(CGSDisplayID, CGSPaletteRef);

CGSGetActiveMenuBarDrawingStyle((CGSConnectionID)[NSApp contextID], &sCachedMenuBarDrawingStyle)

CGSSetWindowListAlpha([NSApp contextID], windowIDList, windowIDCount, 0, fadeTime)

CGSGetWindowBounds([NSApp contextID], talagentWindow, (CGRect *)&talagentWindowBounds)

CGSSetWindowTags(cid, newWindowNumber, tagMask, kCGSMaximumWindowTagBits)
CGSSetWindowTags([NSApp contextID], windowNumber, tagMask, kCGSMaximumWindowTagBits)
CGSClearWindowListTags([NSApp contextID], [fullScreenWindowIDs mutableBytes], windowIDCount, tagMask, kCGSMaximumWindowTagBits)

CGSReleaseWindowList(cid, (CGSWindowIDList)wids, count

                     // Get window counts and lists.
                     extern CGError CGSGetWindowCount(const CGSConnection cid, CGSConnection targetCID, int* outCount);
                     extern CGError CGSGetWindowList(const CGSConnection cid, CGSConnection targetCID, int count, int* list, int* outCount);
                     
                     // Get on-screen window counts and lists.
                     extern CGError CGSGetOnScreenWindowCount(const CGSConnection cid, CGSConnection targetCID, int* outCount);
                     extern CGError CGSGetOnScreenWindowList(const CGSConnection cid, CGSConnection targetCID, int count, int* list, int* outCount);
                     
                     // Per-workspace window counts and lists.
                     extern CGError CGSGetWorkspaceWindowCount(const CGSConnection cid, CGSWorkspace workspaceNumber, int *outCount);
                     extern CGError CGSGetWorkspaceWindowList(const CGSConnection cid, CGSWorkspace workspaceNumber, int count, int* list, int* outCount);
                     
                     // Window Level
                     extern CGError CGSGetWindowLevel(const CGSConnection cid, CGSWindow wid, CGWindowLevel *level);
                     extern CGError CGSSetWindowLevel(const CGSConnection cid, CGSWindow wid, CGWindowLevel level);
                     
                     // Window ordering
                     typedef enum _CGSWindowOrderingMode {
                         kCGSOrderAbove                =  1, // Window is ordered above target.
                         kCGSOrderBelow                = -1, // Window is ordered below target.
                         kCGSOrderOut                  =  0  // Window is removed from the on-screen window list.
                     } CGSWindowOrderingMode;
                     
                     extern CGError CGSOrderWindow(const CGSConnection cid, const CGSWindow wid, CGSWindowOrderingMode place, CGSWindow relativeToWindowID /* can be NULL */);
                     extern CGError CGSWindowIsOrderedIn(const CGSConnection cid, const CGSWindow wid, Boolean *result);
                     
                     extern CGError CGSUncoverWindow(const CGSConnection cid, const CGSWindow wid);
                     extern CGError CGSFlushWindow(const CGSConnection cid, const CGSWindow wid, int unknown /* 0 works */ );
                     
                     // Position
                     extern CGError CGSGetWindowBounds(CGSConnection cid, CGSWindowID wid, CGRect *outBounds);
                     extern CGError CGSGetScreenRectForWindow(const CGSConnection cid, CGSWindow wid, CGRect *outRect);
                     extern CGError CGSMoveWindow(const CGSConnection cid, const CGSWindow wid, CGPoint *point);
                     extern CGError CGSSetWindowTransform(const CGSConnection cid, const CGSWindow wid, CGAffineTransform transform);
                     extern CGError CGSGetWindowTransform(const CGSConnection cid, const CGSWindow wid, CGAffineTransform * outTransform);
                     extern CGError CGSSetWindowTransforms(const CGSConnection cid, CGSWindow *wids, CGAffineTransform *transform, int n);
                     
                     // Alpha
                     extern CGError CGSSetWindowAlpha(const CGSConnection cid, const CGSWindow wid, float alpha);
                     extern CGError CGSSetWindowListAlpha(const CGSConnection cid, CGSWindow *wids, int count, float alpha);
                     extern CGError CGSGetWindowAlpha(const CGSConnection cid, const CGSWindow wid, float* alpha);
                     
                     // Brightness
                     extern CGError CGSSetWindowListBrightness(const CGSConnection cid, CGSWindow *wids, float *brightness, int count);
                     
                     // Workspace
                     extern CGError CGSMoveWorkspaceWindows(const CGSConnection connection, CGSWorkspace toWorkspace, CGSWorkspace fromWorkspace);
                     extern CGError CGSMoveWorkspaceWindowList(const CGSConnection connection, CGSWindow *wids, int count, CGSWorkspace toWorkspace);
                     
                     // Properties
                     extern CGError CGSGetWindowProperty(const CGSConnection cid, CGSWindow wid, CGSValue key, CGSValue *outValue);
                     extern CGError CGSSetWindowProperty(const CGSConnection cid, CGSWindow wid, CGSValue key, CGSValue *outValue);
                     
                     // Owner
                     extern CGError CGSGetWindowOwner(const CGSConnection cid, const CGSWindow wid, CGSConnection *ownerCid);
                     extern CGError CGSConnectionGetPID(const CGSConnection cid, pid_t *pid, const CGSConnection ownerCid);
                     
                     
                     extern CGError CGSGetWindowEventMask(const CGSConnection cid, const CGSWindow wid, uint32_t *mask);
                     extern CGError CGSSetWindowEventMask(const CGSConnection cid, const CGSWindow wid, uint32_t mask);
                     
                     //  Functions
                     extern OSStatus CGSGetWindowCount(const CGSConnection cid, CGSConnection targetCID, int* outCount);
                     extern OSStatus CGSGetWindowList(const CGSConnection cid, CGSConnection targetCID, int count, int* list, int* outCount);
                     
                     extern OSStatus CGContextCopyWindowContentsToRect(const CGContextRef cref, const CGRect size, const CGSConnection, const CGSWindow wid);
                     //extern OSStatus CGContextCopyDisplayContentsToRect(int, CGRect r, ...);
                     
/*  CGSGetSharedWindow:
 cid:        Connection of the calling app (_CGSDefaultConnection())
 wid:        Window id of window that we want shared access to
 unknown:    Passing in 1 here seems to do the trick
 unknown2:   0 works
 */
                     extern OSStatus CGSGetSharedWindow(const CGSConnection cid, const CGSWindow wid, int unknown, int unknown2);
                     
/*  CGWindowContextCreate:
 Creates a context based on contents of the window referenced by wid. If wid is not owned by the calling
 process, the window needs to be shared (using CGSSharedWindow) first.
 cid:    Connection of the calling app (_CGSDefaultConnection())
 wid:    ID of window forming the basis of the new context
 area:   Area of the window we're interested in capturing
 */
                     extern CGContextRef CGWindowContextCreate(const CGSConnection cid, const CGSWindow wid, const CGRect area);
                     
/*  CGContextGetPixelAccess:
 Gets pixel access to the given context.
 */
                     extern uint32_t*    CGContextGetPixelAccess(const CGContextRef cref); //, const CGSWindow wid);
                     
/*  CGPixelAccessLock, Unlock:
 Locks and unlocks pixel access.
 
 pixel:  Value returned from CGContextGetPixelAccess.
 */
                     extern OSStatus        CGPixelAccessLock(uint32_t *pixel);
                     extern OSStatus        CGPixelAccessUnlock(uint32_t *pixel);
                     
/*  CGPixelAccessCreateImageFromRect:
 Creates an image using the passed-in pixel data (obtained using CGContextGetPixelAccess),
 having the specified size.
 pixel:  The pixels
 size:   Size of resulting image (?)
 */
                     extern CGImageRef   CGPixelAccessCreateImageFromRect(uint32_t* pixel, const CGRect size);
                     
                     extern OSStatus        CGSSetDebugOptions(uint32_t opts);
                     
/*  CGSFindWindowAndOwner:
 cid:        Connection id of calling application
 unknown1:   Should be 0
 unknown2:   Should be 1
 unknown3:   Should be 0
 loc:        Location on screen to probe
 unknown4:   No clue
 window_id:  ID of window found at loc
 connection_id:  ID of connection owning window at loc
 */
                     extern OSStatus        CGSFindWindowAndOwner(const CGSConnection cid, int unknown1, int unknown2, int unknown3, CGPoint *loc, uint32_t *unknown4, CGSWindow *window_id, CGSConnection *connection_id);

		struct CPSProcessSerNum
		{
			UInt32				lo;
			UInt32				hi;
		};

		typedef UInt32	CPSAppFlavour;
		typedef UInt32	CPSProcAttributes;

		struct CPSProcessInfoRec
		{
			CPSProcessSerNum	Parent;
			UInt64				LaunchDate;
			CPSAppFlavour		Flavour;
			CPSProcAttributes	Attributes;
			UInt32				ExecFileType;
			UInt32				ExecFileCreator;
			UInt32				UnixPID;
		};

		typedef enum _CGSWindowOrderingMode {
			kCGSOrderAbove                =  1, // Window is ordered above target.
			kCGSOrderBelow                = -1, // Window is ordered below target.
			kCGSOrderOut                  =  0  // Window is removed from the on-screen window list.
		} CGSWindowOrderingMode;

		extern CGSConnection CGSMainConnectionID();
		extern int CGSFindWindowAndOwner( CGSConnection conID, int a, int b, int c, CGPoint* thapoint, CPSProcessSerNum* p1, CPSProcessSerNum* p2, CPSProcessSerNum* p3 );
		extern OSErr CPSGetWindowOwner( CGSWindow windowNumber, CPSProcessSerNum* psn );
		extern OSErr CPSGetProcessInfo( CPSProcessSerNum* psn, CPSProcessInfoRec* info, char* path, int maxPathLen, int* len, char* name, int maxNameLen);
		
		extern OSStatus CGSGetWindowLevel( const CGSConnection cid, CGSWindow wid, int* level );
		//extern OSStatus CGSSetWindowAlpha( const CGSConnection cid, const CGSWindow wid, float alpha );
		
		extern OSStatus CGSOrderWindow( const CGSConnection cid, const CGSWindow wid, CGSWindowOrderingMode place, CGSWindow relativeToWindowID ); 
		
		//extern OSStatus CGSGetScreenRectForWindow( const CGSConnection cid, const CGSWindow wid, CGRect* rect );
		
		//extern OSStatus __CGSSetWindowRegion( const CGSConnection cid, CGSWindow wid, CGRect region );

```