Welcome to the Doom-2016-ios-ipados.

I did not make this, it was originally forked from IBUHS's repository, although i did build the ipa so it can be downloaded and sideloaded using ILOADER.
All game files must be provided and legitimately owned, none included, simply take the DOOM folder from "steamapps/common" on your windows PC and copy the folder to your iPhone or iPad via iTunes or another tool, make sure the DOOM folder goes inside the DOOM folder in your iPad or iPhones file app

It is essentially a recompiled Windows DOOM runtime for iPadOS/IOS 26+, built via GitHub Actions with KosmicKrisp (libvulkan_kosmickrisp.dylib), ad-hoc entitlement signing for iloader 2.4.8 or later

Highlights:
Elevated Memory Entitlements: Ad-hoc codesign embeds ios/app/DOOM.entitlements (com.apple.developer.kernel.increased-memory-limit and com.apple.developer.kernel.extended-virtual-addressing) into Payload/DOOM.app before zipping the IPA so iloader 2.4.8 can request higher memory limits without relying on server-side login workarounds.

Future:
MetalFX upscaling and frame generation integration as well as decreasing memory consumption where possible, currently tested on iPad Air M4 (iPadOS 27.0.1) 60fps stable with 4-6gb of memory usage on high-ultra settings
