+++
title = "AccessKit now supports iOS thanks to NLnet"
path = "accesskit-now-supports-ios-thanks-to-nlnet"
authors = ["Arnold Loubriat"]
date = 2026-12-06
+++

I am happy to announce that AccessKit users can now target most Apple devices thanks to the new iOS adapter. Build the same semantic tree, integrate the new iOS adapter API in your toolkit and run it on the iPhone, iPad, Apple TV and more.

The [Slint UI toolkit](https://slint.dev/) already uses this new adapter. Non-Rust users can also take advantage of it through the updated C bindings, as the [Godot game engine](https://godotengine.org/) already does.

The main repository now contains an [application](https://github.com/AccessKit/accesskit/tree/main/example_common) demonstrating how to integrate this adapter and others. It will be expanded in the future to also teach how to build accessible widgets.

All of this was made possible thanks to the [NLnet Foundation](https://nlnet.nl/) and the NGI0 Commons Fund. I am grateful they chose to fund [this project](https://nlnet.nl/project/AccessKit-iOS/). They are still looking for interesting and useful projects to support. Check their currently open calls to see if they can help you or a project you care about.

## Other highlights from the project in 2026

The data schema gained the ability to represent subtrees, allowing several components to each provide part of the accessibility tree. These parts are merged and exposed to the platform as a single tree. The first user of this feature is the Servo web browser, which pushes one subtree per browser tab.

While there is still a lot to be done, documentation of the data schema was significantly improved thanks to [Eshaan Sood](https://github.com/blinding-pixels).

The core crate and the Windows adapter received performance improvements, and we fixed a lot of bugs and continued increasing the coverage of node properties on other platforms.

## Next steps

With the iOS project completed, I will return to supporting more use cases and making the library more efficient. AccessKit has gained some attention recently as more and more people use AI agents to interact with their machines. A semantic representation of an application, as provided by AccessKit, is very convenient for this type of interaction. The backlog of issues has grown quite a bit as a result and I will need time to catch up.

Support for text inputs on iOS will be difficult to integrate in most toolkits with the current API shape; I will need to coordinate with other projects to fix this.

I am quitting my current job in the fintech industry to focus on user interfaces. I will be working closely with the team behind the Slint toolkit and I should have more time to dedicate to AccessKit.

Thanks again to NLnet for their financial support. Thanks to everybody who tried building something with AccessKit. Thanks to all the people who reported bugs and suggested improvements, your different perspectives are incredibly valuable.

If you think AccessKit is an important part of the software stack, you can [sponsor me](https://github.com/sponsors/DataTriny) to support its continued development. I am also available for contract work on UX and UI accessibility ([get in touch](mailto:arnold.loubriat@outlook.com)).