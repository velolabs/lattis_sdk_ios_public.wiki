## Following this steps you can add `LattisSDK` into your React Native project.
1. Open the iOS project using Xcode.
`.xcworkspace` or `.xcodeproj` file in `ios` directory of your RN project.
2. Add `LattisSDK.framework` and `Oval.framework` files into your project.
You can find this files in the root directory of this repository.
3. Add KeychainSwift and CryptoSwift frameworks into your project.
You can use Carthage to build .framework files or you can add this two as nested projects into your .xcworkspace. 
4. Open General tab of your project target settings. Make sure you can see all 4 previously added frameworks in `Frameworks, Libraries, and Embedded Content` section. Make sure all 4 frameworks has `Embed & Sign` selected on the right side.
5. Add `RNEllipseManager` Objective-C class into your project.
You can find it's .h and .m files in `ReactNative/Sources` directory.