# Diet Drink

A tapping game for iPhone, including both iPhone Duo screens, with an iOS 6 look. Tap the can to drink it. Finish 100 cans to win.

- **1 player:** beat the clock.
- **2 players:** split screen, first to 100 wins.
- Three taps empties a can. Tap too fast and the fizz fills up, so you burp and have to wait.

## Get the IPA

Every push to `main` builds `diet-drink-Game.ipa` and adds it to the Releases page.

The IPA is **unsigned**, so an iPhone won't install it as it is. Sign it with your own Apple ID using a sideloading tool such as AltStore or Sideloadly. Apps signed with a free Apple ID stop working after 7 days and must be signed again.

## Build it in Xcode

Open `DietDrink.xcodeproj`, choose your team under Signing & Capabilities, and run it on your iPhone. It needs iOS 15 or later.

The whole game is in `DietDrink/index.html`. The Swift code only shows that page.
