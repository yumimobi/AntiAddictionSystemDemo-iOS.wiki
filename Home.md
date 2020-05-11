# 1. Get Started
This guide is intended for publishers who want to integrate the AntiAddictionSystem.

## 1.1 Prerequisites
- Xcode 10 or higher
- iOS 8.0 or higher
- Add the following parameters into the info.plist. You can find the info.plist in your Xcode project.

`warning: You can contact PM for all of these IDs .`
   ```
    <key>gamecode</key>
	<string>123</string>
	<key>zchannelid</key>
	<string>123</string>
	<key>zkey</key>
	<string>3756116173</string>
   ```

# 2. Import SDK
## 2.1 CocoaPods (preferred)
The simplest way to import the SDK into an iOS project is to use CocoaPods. Open your project's Podfile and add this line to your app's target:
```
pod 'AtmosplayAds'
```

Then from the command line run:
```
pod install --repo-update
```

If you're new to CocoaPods, see their [official documentation](https://guides.cocoapods.org/using/using-cocoapods) for info on how to create and use Podfiles.

## 2.2 Manual download  
1. Download and unzip the [SDK framework](https://adsdk.yumimobi.com/iOS/AtmosplayAds/3.0.0_2019122001.tar.bz2) directly, and import the following folder into your Xcode project:

<img src='resources/add_files.png'>

2. Add the `-ObjC` linker flag to Other Linker Flags in your project's build settings:

<img src='resources/add_objc.png'>

3. Add the following frameworks to your project by clicking on your application’s target, then clicking Build Phases and expanding the Link Binary With Libraries group.  

   The AntiAddictionSystem SDK requires the following frameworks:

    - `AdSupport`

# 3. Integration
## 3.1 Monitor Delegate
You should monitor the SDK's delegate, the control the app's logic.
For example:
You should listening the `userClickLoginButtonInPaymentWarningVc`, then show the login UI.

```
// import the public header
#import <AntiAddictionSystem/AANotification.h>
@interface AAViewController ()<AANotificationDelegate>
@end

@implementation AAViewController

- (void)viewDidLoad
{
   [super viewDidLoad];
   // set delegate
   [AANotification shared].delegate = self;
}

// Monitor Delegate
#pragma mark - notification delegate
// Privacy policy callback   
// Tells the delegate that a privacy policy view has been shown.
- (void)privacyPolicyViewControllerHasBeenShown {
    NSLog(@"AA---privacyPolicyViewControllerHasBeenShown");
}
// Tells the delegate that the user has been agreed the private policy.
- (void)userAgreesToPrivacyPolicy {
    NSLog(@"AA---userAgreesToPrivacyPolicy");
}

// Login callback
// Tells the delegate that user login success.
- (void)loginSuccessWith:(NSString *)zplayKey {
    NSLog(@"AA---loginSuccess");
}
// Tells the delegate that user login failed.
- (void)loginFail {
    NSLog(@"AA---loginFail");
}
// Tells the delegate that a login view has been shown.
- (void)loginViewControllerHasBeenShown {
    NSLog(@"AA---loginViewControllerHasBeenShown");
}
// Tells the delegate that a login view has been dismissed.
- (void)loginViewControllerHasBeenDismissed {
    NSLog(@"AA---loginViewControllerHasBeenDismissed");
}
// Tells the delegate that user login out.
- (void)loginOutSuccessfull {
    NSLog(@"AA---loginOutSuccessful");
}

// Auth callback
// Tells the delegate that an auth view has been shown.
- (void)userAuthVcHasBeenShown {
    NSLog(@"AA---userAuthVcHasBeenShown");
}
// Tells the deledate that user auth success.
- (void)userAuthSuccessWithRemainTime:(NSNumber *)remainTime {
    NSLog(@"AA---userAuthSuccess");
}

// Warning view callback
// You should listen to the following callbcaks and modify your app's UI logic.
// Tells the delegate that an warning view has been shown.
- (void)warningVcHasBeenShown {
    NSLog(@"AA---warningVcHasBeenShown");
}

// Users cannot purchase in guest mode, so SDK will present a warning view.
// when user click the login button in warning view, you should show the login view.
// User can close the login view and continue the game.
- (void)userClickLoginButtonInPaymentWarningVc {
   NSLog(@"AA---userClickLoginButtonInPaymentWarningVc");
}
// [Important] Receive this callback means the user has been in the game as a guest for a long time
// [Important] SDK pops up a pop-up window for users to log in to continue or exit the game
// [Important] The game should requires the user to log in, and the APP should handle the logic that the user cannot continue the game without login.
- (void)userClickLoginButtonInNoTimeLeftWarningVc {
   NSLog(@"AA---userClickLoginButtonInNoTimeLeftWarningVc");
}
// Tells the delegate that user click the quit button in warning view.
- (void)userClickLoginOutButton {
    NSLog(@"AA---userClickLoginOutButton");
}

// Tells the delegate that user click confirm button in warning view.
- (void)userClickConfirmButton {
    NSLog(@"AA---userClickConfirmButton");
}

// Payment callback
// Tells the delegate user can't purchase in your app.
- (void)paymentIsRestricted {
    [self addLog:@"paymentIsRestricted"];
    NSLog(@"AA---paymentIsRestricted");
}
// Tells the delegate user can purchase in your app.
- (void)paymentUnlimited {
    [self addLog:@"paymentUnlimited"];
    NSLog(@"AA---paymentUnlimited");
}

@end
```

### 3.2 展示隐私政策界面
Call this method when the app start. 
Make sure you call this method every time when app start.

```
// import public header
#import <AntiAddictionSystem/AAPrivacyPolicyViewController.h>

@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AAPrivacyPolicyViewController *privacyPolicyVC;

@end

@implementation AAViewController
- (void)viewDidLoad
{
    [super viewDidLoad];
    [AANotification shared].delegate = self;

}

- (void)viewDidAppear:(BOOL)animated {
    [self showPrivacyPolicyViewController];
}

- (void)showPrivacyPolicyViewController {
    self.privacyPolicyVC = [[AAPrivacyPolicyViewController alloc] init];
    [self.privacyPolicyVC showPrivacyPolicyViewWithRootViewController:rootViewController];
}
@end
```

### 3.3 Login API
Warning: 
The application must choose one of the following login methods to log in. 
After login success, the anti-addiction SDK will automatically pop up the user real-name authentication interface. 
We provide 4 login api as the following.

#### 3.3.1 Anti Addiction SDK login UI
If your APP has no login function and no login interface, use the login function of the anti-addiction SDK to call this interface.

You only need to monitor `loginSuccessWith:`, `loginFail` to determine whether the user has logged in successfully, and then execute the application logic.
```
// import public header
#import <AntiAddictionSystem/AALoginViewController.h>

@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALoginViewController *loginVc;

@end

@implementation AAViewController
- (void)showLoginViewController {
    self.loginVc = [[AALoginViewController alloc] init];
    [self.loginVc showLoginViewControllerWith:rootViewController];
}
@end
```

#### 3.3.2 Login with username and password

If your APP has a login UI, just use our login interface

If the application uses the login interface designed by yourself. You can pass the account and password to the anti-addiction SDK by the following interface.

You only need to monitor `loginSuccessWith:`, `loginFail`  to determine whether the user has logged in successfully, and then execute the application logic.
```
// import public header
#import <AntiAddictionSystem/AALogin.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

- (void)userNameAndPasswordLogin {
    self.loginManager = [[AALogin alloc] init];
    [self.loginManager loginWithUserName:@"userName" password:@"password" success:^(NSString * _Nonnull zplayID) {
    } 
    failure:^(NSError * _Nonnull error) {    
    }];
}
```

#### 3.3.3 Login with third-party SDK
If your APP has access to WeChat SDK, QQ SDK, or the other SDK, you need to call this interface.

After login with Wechat or QQ, you can get one unique user ID. Then pass the unique ID to anti-addiction SDK by the following interface.

You should monitor `loginSuccessWith:`, `loginFail`  to determine whether the user has logged in successfully, and then execute the application logic.

```
#import <AntiAddictionSystem/AALogin.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

- (void)loginWithThirdParty {
    self.loginManager = [[AALogin alloc] init];
    //token: unique id return by other SDK
    //otherID: unique id return by other SDK
    //platformName: contact PM for this parameter
    [self.loginManager loginWithPlatformToken:@"token" otherID:@"otherID" platformName:@"wx"];
}
```

#### 3.3.4 Login with Zplay SDK
`注：如您使用Zplay封装的三方登录SDK，请使用以下接口`

If you use the SDK developed by Zplay, you can get a ZplayID after login. Pass the ZplayID to anti-addiction SDK.

You should monitor `loginSuccessWith:`, `loginFail`  to determine whether the user has logged in successfully, and then execute the application logic.
```
#import <AntiAddictionSystem/AALogin.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

- (void)loginWithZplayID {
    self.loginManager = [[AALogin alloc] init];
    //zplayID: return by zplay sdk.
    [self.loginManager loginWithZplayID:@"zplayID"];
}
```

### 3.4 退出用户登录状态
If user can change account in your app, you should call the following interface before account changing.
```
// 导入头文件
#import <AntiAddictionSystem/AALogin.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

- (void)loginOut {
    self.loginManager = [[AALogin alloc] init];
    // 使用Zplay登录SDK
    [self.loginManager loginOut];
}
```

### 3.5 Real-name authentication in the tourist mode
Before Login success, user is in tourist mode. 
In this mode, you can show the auth view by following interface.

```
#import <AntiAddictionSystem/AAUserAuthenticationViewController.h>

@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AAUserAuthenticationViewController *authVc;

@end

@implementation AAViewController
- (void)showAuthViewController {
    self.authVc = [[AAUserAuthenticationViewController alloc] init];
    [self.authVc showUserAuthenticationViewControllerWith:rootViewController];
}
@end
```

### 3.6 Payment API
According to Chinese regulations, there is a limit on the single payment amount and the cumulative monthly payment amount of minors in the game. So before user payment, the interface `checkNumberLimitBeforePayment:` needs to be called.

If the user pays successfully, you should call `reportNumberAfterPayment`.

#### 3.6.1 Check if this user purchase can be paid
You should listen `paymentIsRestricted`, `paymentUnlimited`.
```
#import <AntiAddictionSystem/AAPayNumberReport.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AAPayNumberReport *payReport;

@end

@implementation AAViewController

- (void)payMethodOne {
    self.payReport = [[AAPayNumberReport alloc] init];
    // payNumber: Payment amount, Unit penny
    [self.payReport checkNumberLimitBeforePayment:payNumber];
}
@end
```

#### 3.6.2  Report to anti-AddictionSDK after user pays successfully
```
#import <AntiAddictionSystem/AAPayNumberReport.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AAPayNumberReport *payReport;

@end

@implementation AAViewController

- (void)payMethodOne {
    self.payReport = [[AAPayNumberReport alloc] init];
    // payNumber: Payment amount, Unit penny
    [self.payReport reportNumberAfterPayment:payNumber];
}
@end
```

### 3.7 Other API
#### 3.7.1 Get user login status

```
typedef enum : NSUInteger {
    // Unknow
    AAUserLoginUnknow,
    // tourist mode
    AAUserNotLogin,
    // regular mode
    AAUserIsLogin
}AAUserLoginStatus;
```

```
#import <AntiAddictionSystem/AANotification.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

@implementation AAViewController
- (void)getUserLoginStatusMethod {
   AAUserLoginStatus loginStatus = 0;
   self.loginManager = [[AALogin alloc] init];
   loginStatus = [self.loginManager getUserLoginStatus];
}
@end
```
#### 3.7.2 Get user auth status

```
typedef enum : NSUInteger {
    // unknow
    AAUserAgeUnknow,
    // adult
    AAUserAdult,
    // under 18
    AAUserUnderAge
}AAUserAgeGroup;
```

```
#import <AntiAddictionSystem/AANotification.h>
@interface AAViewController ()<AANotificationDelegate>
@property (nonatomic) AALogin *loginManager;

@end

@implementation AAViewController
- (void)getUserAuthStatusMethod {
   AAUserAgeGroup authStatus = 0;
   self.loginManager = [[AALogin alloc] init];
   authStatus = [self.loginManager getUserAuthenticationIdentity];
}
@end

```