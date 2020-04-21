This wiki contains the features implemented in the PWA version of Rocket.chat, in order of their development.

1. Service Worker: register a service worker, cache the requests for offline usage. [File/Commit](https://github.com/WideChat/Rocket.Chat/commit/752f7fbfa7599fab44cbbd4643389a2f170761f1#diff-7a7a9fab4ca3224cad19254b6aba0be3) for a reference. [Upstream PR](https://github.com/RocketChat/Rocket.Chat/pull/17269)

2. Chat message collections, prefetch messages after startup. Files/Commits([ChatMessage collection](https://github.com/WideChat/Rocket.Chat/commit/fbd11856a7870fd780858f51c61ea9cb746ef5c2) , [prefetch Messages](https://github.com/WideChat/Rocket.Chat/commit/ee9b2bc53a7f73da44383af176fccb95e7cdefa5)) for reference. [Upstream PR](https://github.com/RocketChat/Rocket.Chat/pull/17367)

3. Store local messages/edits in offline mode, and send after the online connection. Files/Commits([store messages](https://github.com/WideChat/Rocket.Chat/commit/2b2dcc807547799cbd23ce3470bec9c0558ff296), [attachements](https://github.com/WideChat/Rocket.Chat/commits/karan_pwa_3?before=f52b85494a01aa7b424673c5231ba3e728a4ece2+140), [sidenav](https://github.com/WideChat/Rocket.Chat/commit/07db7f64e2ff0d7b38659355ceb3669f4ad7278f)) for reference.

4. Make Sidebar as home in mobile view. [File/Commit](https://github.com/WideChat/Rocket.Chat/commit/6f94c7fe6ee9520b7fbd99004222e7eb9d4a625b) for reference. ([Upstream PR#17375](https://github.com/RocketChat/Rocket.Chat/pull/17375)). [Upstream PR](https://github.com/RocketChat/Rocket.Chat/pull/17375)

5. Show search bar in mobile view, move sort action to preferences. Files/Commits([searchBar](https://github.com/WideChat/Rocket.Chat/commit/0902875a7d9078209d90f9628b347f075de9d3b5), [sort](https://github.com/WideChat/Rocket.Chat/commit/66cde2a3f1dfb12715ce5937ac820a720ec48b8b)) for reference.

6. Increase font, move reconnection status to bottom. Files/Commits([font](https://github.com/WideChat/Rocket.Chat/commit/fe4bd86ce06d72b522447ebda9deb94cd3486c57) [status](https://github.com/WideChat/Rocket.Chat/commit/dcb50dd900c9ff8adc9ce76cf10acca0bf799348)) for reference.

7. Improve chatroom UI, add search messages, header colour, message action on touch. Files/Commits([search](https://github.com/WideChat/Rocket.Chat/commit/d5943a2bc7d9f3e5baac0b8ea0738da0f4ea6d06), [touch](https://github.com/WideChat/Rocket.Chat/commit/b2653100f3c75e1d1be15c51fba0003777030ae1)) for reference.

8. Add share functionality. [File/Commit](https://github.com/WideChat/Rocket.Chat/commit/c257080684f0d7076a04c83c6a7308b638ee8d74) for reference.

9. Add cypress test for PWA. [File/Commit](https://github.com/WideChat/Rocket.Chat/commit/f8dfd9f84a2c87370eda8360f4089bf9fad1d3bf) for reference.

**NOTE:** The reference files/commits are old, and mentioned here only to provide source files modified for the corresponding feature. 