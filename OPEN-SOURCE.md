# Open source in ezDNS

**We didn't build this alone.** ezDNS stands on work that a great many people chose to share. Here is every part we found inside version 0.5.4, who made it and the licence they chose. Thank you, all of you.

## The ones you'd miss first

- **Hickory DNS** reads and writes DNS messages, the language ezDNS speaks all day.
- **Rustls and AWS-LC** seal the envelope, so your lookups travel encrypted.
- **Tokio** lets ezDNS handle many lookups at the same time.
- **SQLite** keeps your activity history on your own device.
- **Rust** is the language the heart of ezDNS is written in.
- **Tauri and Jetpack Compose** draw the windows on Windows and Linux, and the screens on Android.

## Everything inside

There are 468 parts. Open a group to see them; the number on the right takes you to the full licence text. You can also read [all the texts in one file](OPEN-SOURCE-LICENCES.txt). Some libraries may leave nothing behind in the finished app. We list those too, because one name too many is better than one forgotten.

<details><summary><strong>Rust packages (323)</strong></summary>

| Part and source | Licence | Copyright | In ezDNS for | Text |
|---|---|---|---|---|
| [aead](https://github.com/RustCrypto/traits) 0.5.2 | MIT OR Apache-2.0 | Copyright (c) 2019 The RustCrypto Project Developers; Copyright (c) 2019 MobileCoin, LLC | All | [2](OPEN-SOURCE-LICENCES.txt#L36) |
| [aes](https://github.com/RustCrypto/block-ciphers) 0.8.4 | MIT OR Apache-2.0 | Copyright (c) 2018 Artyom Pavlov | All | [3](OPEN-SOURCE-LICENCES.txt#L68) |
| [aes-gcm](https://github.com/RustCrypto/AEADs) 0.10.3 | Apache-2.0 OR MIT | Copyright (c) 2019 The RustCrypto Project Developers | All | [4](OPEN-SOURCE-LICENCES.txt#L99) |
| [aho-corasick](https://github.com/BurntSushi/aho-corasick) 1.1.5 | Unlicense OR MIT | Copyright (c) 2015 Andrew Gallant | Windows, Linux | [5](OPEN-SOURCE-LICENCES.txt#L130) |
| [android\_system\_properties](https://github.com/nical/android_system_properties) 0.1.7 | MIT OR Apache-2.0 | Copyright 2016 Nicolas Silva; Copyright (c) 2013 Nicolas Silva | Android | [7](OPEN-SOURCE-LICENCES.txt#L441) |
| [anyhow](https://github.com/dtolnay/anyhow) 1.0.105 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [arc-swap](https://github.com/vorner/arc-swap) 1.9.5 | MIT OR Apache-2.0 | Copyright (c) 2017 arc-swap developers | Linux | [10](OPEN-SOURCE-LICENCES.txt#L703) |
| [argon2](https://github.com/RustCrypto/password-hashes/tree/master/argon2) 0.5.3 | MIT OR Apache-2.0 | Copyright (c) 2021-2024 The RustCrypto Project Developers | All | [11](OPEN-SOURCE-LICENCES.txt#L734) |
| [asn1-rs](https://github.com/rusticata/asn1-rs.git) 0.7.2 | MIT OR Apache-2.0 | Copyright (c) 2017 Pierre Chifflier | All | [12](OPEN-SOURCE-LICENCES.txt#L765) |
| [async-broadcast](https://github.com/smol-rs/async-broadcast) 0.7.2 | MIT OR Apache-2.0 | Copyright 2020 Yoshua Wuyts; Copyright (c) 2020 Yoshua Wuyts | Linux | [13](OPEN-SOURCE-LICENCES.txt#L796) |
| [atk](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [atk-sys](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [atomic-waker](https://github.com/smol-rs/atomic-waker) 1.1.2 | Apache-2.0 OR MIT | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [aws-lc-rs](https://github.com/aws/aws-lc-rs) 1.18.1 | ISC AND (Apache-2.0 OR ISC) |  | All | [18](OPEN-SOURCE-LICENCES.txt#L1216) |
| [aws-lc-sys](https://github.com/aws/aws-lc-rs) 0.45.0 | ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0) | Copyright (c) 2014-2024 Google Inc.; Copyright (c) 2025-2026 Google Inc.; Copyright (c) 1998-2011 The OpenSSL Project. All rights reserved.; Copyright (c) 1995-1998 Eric Young (eay@cryptsoft.com). All rights reserved. | All | [16](OPEN-SOURCE-LICENCES.txt#L866) |
| [axum](https://github.com/tokio-rs/axum) 0.8.9 | MIT | Copyright (c) 2019 axum Contributors | Mac, Windows, Linux | [19](OPEN-SOURCE-LICENCES.txt#L1424) |
| [axum-core](https://github.com/tokio-rs/axum) 0.5.6 | MIT | Copyright (c) 2019–2025 axum Contributors | Mac, Windows, Linux | [20](OPEN-SOURCE-LICENCES.txt#L1455) |
| [base64](https://github.com/marshallpierce/rust-base64) 0.22.1 | MIT OR Apache-2.0 | Copyright (c) 2015 Alice Maz | All | [21](OPEN-SOURCE-LICENCES.txt#L1488) |
| [base64](https://github.com/marshallpierce/rust-base64) 0.23.1 | MIT OR Apache-2.0 | Copyright (c) 2025 Alice Maz, Marshall Pierce | All | [22](OPEN-SOURCE-LICENCES.txt#L1515) |
| [base64ct](https://github.com/RustCrypto/formats) 1.8.3 | Apache-2.0 OR MIT | Copyright (c) 2014 Steve "Sc00bz" Thomas (steve at tobtu dot com); Copyright (c) 2021-2025 The RustCrypto Project Developers | All | [23](OPEN-SOURCE-LICENCES.txt#L1542) |
| [bitflags](https://github.com/bitflags/bitflags) 1.3.2 | MIT/Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | Android, Linux | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [bitflags](https://github.com/bitflags/bitflags) 2.13.2 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | All | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [blake2](https://github.com/RustCrypto/hashes) 0.10.6 | MIT OR Apache-2.0 | Copyright (c) 2015-2016 The blake2-rfc Developers, Cesar Barros; Copyright (c) 2017 Artyom Pavlov | All | [25](OPEN-SOURCE-LICENCES.txt#L1605) |
| [block-buffer](https://github.com/RustCrypto/utils) 0.10.4 | MIT OR Apache-2.0 | Copyright (c) 2018-2019 The RustCrypto Project Developers | All | [26](OPEN-SOURCE-LICENCES.txt#L1637) |
| [byteorder](https://github.com/BurntSushi/byteorder) 1.5.1 | Unlicense OR MIT | Copyright (c) 2015 Andrew Gallant | Android | [5](OPEN-SOURCE-LICENCES.txt#L130) |
| [bytes](https://github.com/tokio-rs/bytes) 1.12.2 | MIT | Copyright (c) 2018 Carl Lerche | All | [31](OPEN-SOURCE-LICENCES.txt#L2000) |
| [cairo-rs](https://github.com/gtk-rs/gtk-rs-core) 0.18.5 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [cairo-sys-rs](https://github.com/gtk-rs/gtk-rs-core) 0.18.2 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [cfb](https://github.com/mdsteele/rust-cfb) 0.14.0 | MIT | Copyright (c) 2017 Matthew D. Steele | Windows, Linux | [32](OPEN-SOURCE-LICENCES.txt#L2031) |
| [cfg-if](https://github.com/rust-lang/cfg-if) 1.0.5 | MIT OR Apache-2.0 | Copyright (c) 2014 Alex Crichton | All | [33](OPEN-SOURCE-LICENCES.txt#L2058) |
| [chacha20](https://github.com/RustCrypto/stream-ciphers) 0.10.2 | MIT OR Apache-2.0 | Copyright (c) 2019-2026 The RustCrypto Project Developers | All | [34](OPEN-SOURCE-LICENCES.txt#L2089) |
| [chacha20](https://github.com/RustCrypto/stream-ciphers) 0.9.1 | Apache-2.0 OR MIT | Copyright (c) 2019-2023 The RustCrypto Project Developers | All | [35](OPEN-SOURCE-LICENCES.txt#L2120) |
| [chrono](https://github.com/chronotope/chrono) 0.4.46 | MIT OR Apache-2.0 | Copyright (c) 2014, Kang Seonghoon. | All | [36](OPEN-SOURCE-LICENCES.txt#L2151) |
| [cipher](https://github.com/RustCrypto/traits) 0.4.4 | MIT OR Apache-2.0 | Copyright (c) 2016-2020 RustCrypto Developers | All | [37](OPEN-SOURCE-LICENCES.txt#L2396) |
| [combine](https://github.com/Marwes/combine) 4.6.10 | MIT | Copyright (c) 2015 Markus Westerlind | Android | [38](OPEN-SOURCE-LICENCES.txt#L2427) |
| [cookie](https://github.com/SergioBenitez/cookie-rs) 0.18.4 | MIT OR Apache-2.0 | Copyright 2017 Sergio Benitez; Copyright 2014 Alex Chricton; Copyright (c) 2017 Sergio Benitez; Copyright (c) 2014 Alex Crichton | Windows, Linux | [39](OPEN-SOURCE-LICENCES.txt#L2454) |
| [core-foundation](https://github.com/servo/core-foundation-rs) 0.10.1 | MIT OR Apache-2.0 | Copyright (c) 2012-2013 Mozilla Foundation | Mac | [40](OPEN-SOURCE-LICENCES.txt#L2486) |
| [core-foundation-sys](https://github.com/servo/core-foundation-rs) 0.8.7 | MIT OR Apache-2.0 | Copyright (c) 2012-2013 Mozilla Foundation | Mac | [40](OPEN-SOURCE-LICENCES.txt#L2486) |
| [cpufeatures](https://github.com/RustCrypto/utils) 0.2.17 | MIT OR Apache-2.0 | Copyright (c) 2020-2025 The RustCrypto Project Developers | All | [41](OPEN-SOURCE-LICENCES.txt#L2517) |
| [cpufeatures](https://github.com/RustCrypto/utils) 0.3.2 | MIT OR Apache-2.0 | Copyright (c) 2020-2026 The RustCrypto Project Developers | All | [42](OPEN-SOURCE-LICENCES.txt#L2548) |
| [critical-section](https://github.com/rust-embedded/critical-section) 1.2.0 | MIT OR Apache-2.0 | Copyright (c) 2022 The critical-section authors | All | [43](OPEN-SOURCE-LICENCES.txt#L2579) |
| [crossbeam-channel](https://github.com/crossbeam-rs/crossbeam) 0.5.17 | MIT OR Apache-2.0 | Copyright (c) 2019 The Crossbeam Project Developers; Copyright (c) 2009 The Go Authors. All rights reserved. | Windows, Linux | [44](OPEN-SOURCE-LICENCES.txt#L2610) |
| [crossbeam-queue](https://github.com/crossbeam-rs/crossbeam) 0.3.14 | MIT OR Apache-2.0 | Copyright (c) 2019 The Crossbeam Project Developers | Linux | [44](OPEN-SOURCE-LICENCES.txt#L2610) |
| [crossbeam-utils](https://github.com/crossbeam-rs/crossbeam) 0.8.23 | MIT OR Apache-2.0 | Copyright (c) 2019 The Crossbeam Project Developers | Windows, Linux | [44](OPEN-SOURCE-LICENCES.txt#L2610) |
| [crypto-common](https://github.com/RustCrypto/traits) 0.1.7 | MIT OR Apache-2.0 | Copyright (c) 2021 RustCrypto Developers | All | [45](OPEN-SOURCE-LICENCES.txt#L2643) |
| [crypto\_box](https://github.com/RustCrypto/nacl-compat/tree/master/crypto_box) 0.9.1 | Apache-2.0 OR MIT | Copyright (c) 2020-2023 The RustCrypto Project Developers | All | [46](OPEN-SOURCE-LICENCES.txt#L2674) |
| [crypto\_secretbox](https://github.com/RustCrypto/nacl-compat/tree/master/crypto_secretbox) 0.1.1 | Apache-2.0 OR MIT | Copyright (c) 2019-2023 The RustCrypto Project Developers | All | [35](OPEN-SOURCE-LICENCES.txt#L2120) |
| [ctor](https://github.com/mmastrac/linktime) 1.0.14 | Apache-2.0 OR MIT |  | Windows, Linux | [47](OPEN-SOURCE-LICENCES.txt#L2705) |
| [ctr](https://github.com/RustCrypto/block-modes) 0.9.2 | MIT OR Apache-2.0 | Copyright (c) 2018-2022 RustCrypto Developers; Copyright (c) 2018 Artyom Pavlov | All | [48](OPEN-SOURCE-LICENCES.txt#L2716) |
| [curve25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek/tree/main/curve25519-dalek) 4.1.3 | BSD-3-Clause | Copyright (c) 2016-2021 isis agora lovecruft. All rights reserved.; Copyright (c) 2016-2021 Henry de Valence. All rights reserved.; Copyright (c) 2012 The Go Authors. All rights reserved. | All | [49](OPEN-SOURCE-LICENCES.txt#L2748) |
| [data-encoding](https://github.com/ia0/data-encoding) 2.11.1 | MIT | Copyright (c) 2015-2020 Julien Cretin; Copyright (c) 2017-2020 Google Inc. | All | [50](OPEN-SOURCE-LICENCES.txt#L2819) |
| [der-parser](https://github.com/rusticata/der-parser.git) 10.0.0 | MIT OR Apache-2.0 | Copyright (c) 2017 Pierre Chifflier | All | [12](OPEN-SOURCE-LICENCES.txt#L765) |
| [deranged](https://github.com/jhpratt/deranged) 0.5.9 | MIT OR Apache-2.0 | Copyright 2024 Jacob Pratt et al.; Copyright (c) 2024 Jacob Pratt et al. | All | [51](OPEN-SOURCE-LICENCES.txt#L2847) |
| [digest](https://github.com/RustCrypto/traits) 0.10.7 | MIT OR Apache-2.0 | Copyright (c) 2017 Artyom Pavlov | All | [52](OPEN-SOURCE-LICENCES.txt#L2872) |
| [dirs](https://codeberg.org/dirs/dirs-rs) 7.0.0 | MIT OR Apache-2.0 | Copyright (c) 2018-2019 dirs-rs contributors | Windows, Linux | [53](OPEN-SOURCE-LICENCES.txt#L2903) |
| [dirs-sys](https://github.com/dirs-dev/dirs-sys-rs) 0.5.0 | MIT OR Apache-2.0 | Copyright (c) 2018-2019 dirs-rs contributors | Windows, Linux | [53](OPEN-SOURCE-LICENCES.txt#L2903) |
| [dlopen2](https://github.com/OpenByteDev/dlopen2) 0.8.2 | MIT |  | Linux | [54](OPEN-SOURCE-LICENCES.txt#L2928) |
| [dpi](https://github.com/rust-windowing/winit) 0.1.2 | Apache-2.0 AND MIT | Copyright (c) 2018 Jorge Aparicio; Copyright © 2005-2020 Rich Felker, et al.; Copyright © 1993,2004 Sun Microsystems or; Copyright © 2003-2011 David Schultz or | Windows, Linux | [55](OPEN-SOURCE-LICENCES.txt#L2957) [56](OPEN-SOURCE-LICENCES.txt#L3164) |
| [dunce](https://gitlab.com/kornelski/dunce) 1.0.5 | CC0-1.0 OR MIT-0 OR Apache-2.0 |  | Windows, Linux | [57](OPEN-SOURCE-LICENCES.txt#L3221) |
| [ed25519](https://github.com/RustCrypto/signatures/tree/master/ed25519) 2.2.3 | Apache-2.0 OR MIT | Copyright 2018-2022 RustCrypto Developers; Copyright (c) 2018-2023 RustCrypto Developers | All | [58](OPEN-SOURCE-LICENCES.txt#L3348) |
| [ed25519-dalek](https://github.com/dalek-cryptography/curve25519-dalek/tree/main/ed25519-dalek) 2.2.0 | BSD-3-Clause | Copyright (c) 2017-2019 isis agora lovecruft. All rights reserved. | All | [59](OPEN-SOURCE-LICENCES.txt#L3379) |
| [endi](https://github.com/zeenix/endi) 1.1.1 | MIT |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [enumflags2](https://github.com/meithecatte/enumflags2) 0.7.12 | MIT OR Apache-2.0 | Copyright 2017-2023 Maik Klein, Maja Kądziołka; Copyright (c) 2017-2023 Maik Klein, Maja Kądziołka | Linux | [60](OPEN-SOURCE-LICENCES.txt#L3413) |
| [equivalent](https://github.com/indexmap-rs/equivalent) 1.0.3 | Apache-2.0 OR MIT | Copyright (c) 2016--2023 | All | [61](OPEN-SOURCE-LICENCES.txt#L3444) |
| [erased-serde](https://github.com/dtolnay/erased-serde) 0.4.11 | MIT OR Apache-2.0 |  | Windows, Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [errno](https://github.com/lambda-fairy/rust-errno) 0.3.15 | MIT OR Apache-2.0 | Copyright (c) 2014 Chris Wong | Android, Mac, Linux | [62](OPEN-SOURCE-LICENCES.txt#L3475) |
| [event-listener](https://github.com/smol-rs/event-listener) 5.4.2 | Apache-2.0 OR MIT |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [event-listener-strategy](https://github.com/smol-rs/event-listener-strategy) 0.5.4 | Apache-2.0 OR MIT |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [fallible-iterator](https://github.com/sfackler/rust-fallible-iterator) 0.3.0 | MIT/Apache-2.0 | Copyright (c) 2015 The rust-openssl-verify Developers | All | [63](OPEN-SOURCE-LICENCES.txt#L3506) |
| [fallible-streaming-iterator](https://github.com/sfackler/fallible-streaming-iterator) 0.1.9 | MIT/Apache-2.0 | Copyright (c) 2016 The fallible-streaming-iterator Developers | All | [64](OPEN-SOURCE-LICENCES.txt#L3531) |
| [fastrand](https://github.com/smol-rs/fastrand) 2.5.0 | Apache-2.0 OR MIT |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [field-offset](https://github.com/Diggsey/rust-field-offset) 0.3.6 | MIT OR Apache-2.0 | Copyright (c) 2016-2021 Diggory Blake, and other contributors. | Linux | [65](OPEN-SOURCE-LICENCES.txt#L3556) |
| [fnv](https://github.com/servo/rust-fnv) 1.0.7 | Apache-2.0 / MIT | Copyright (c) 2017 Contributors | All | [66](OPEN-SOURCE-LICENCES.txt#L3583) |
| [foldhash](https://github.com/orlp/foldhash) 0.2.0 | Zlib | Copyright (c) 2024 Orson Peters | All | [67](OPEN-SOURCE-LICENCES.txt#L3614) |
| [form\_urlencoded](https://github.com/servo/rust-url) 1.2.3 | MIT OR Apache-2.0 | Copyright (c) 2013-2016 The rust-url developers | All | [68](OPEN-SOURCE-LICENCES.txt#L3639) |
| [futures-channel](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-core](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-executor](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | Linux | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-io](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | Linux | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-lite](https://github.com/smol-rs/futures-lite) 2.7.0 | Apache-2.0 OR MIT | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [futures-sink](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-task](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [futures-util](https://github.com/rust-lang/futures-rs) 0.3.34 | MIT OR Apache-2.0 | Copyright (c) 2016 Alex Crichton; Copyright (c) 2017 The Tokio Authors | All | [69](OPEN-SOURCE-LICENCES.txt#L3670) |
| [gdk](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gdk-pixbuf](https://github.com/gtk-rs/gtk-rs-core) 0.18.5 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gdk-pixbuf-sys](https://github.com/gtk-rs/gtk-rs-core) 0.18.0 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gdk-sys](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gdkwayland-sys](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [generic-array](https://github.com/fizyk20/generic-array.git) 0.14.7 | MIT | Copyright (c) 2015 Bartłomiej Kamiński | All | [70](OPEN-SOURCE-LICENCES.txt#L3702) |
| [getrandom](https://github.com/rust-random/getrandom) 0.2.17 | MIT OR Apache-2.0 | Copyright (c) 2018-2024 The rust-random Project Developers; Copyright (c) 2014 The Rust Project Developers | All | [71](OPEN-SOURCE-LICENCES.txt#L3729) |
| [getrandom](https://github.com/rust-random/getrandom) 0.3.4 | MIT OR Apache-2.0 | Copyright (c) 2018-2025 The rust-random Project Developers; Copyright (c) 2014 The Rust Project Developers | Windows, Linux | [72](OPEN-SOURCE-LICENCES.txt#L3761) |
| [getrandom](https://github.com/rust-random/getrandom) 0.4.4 | MIT OR Apache-2.0 | Copyright (c) 2018-2026 The rust-random Project Developers; Copyright (c) 2014 The Rust Project Developers | All | [73](OPEN-SOURCE-LICENCES.txt#L3793) |
| [ghash](https://github.com/RustCrypto/universal-hashes) 0.5.1 | Apache-2.0 OR MIT | Copyright (c) 2019 RustCrypto Developers | All | [74](OPEN-SOURCE-LICENCES.txt#L3825) |
| [gio](https://github.com/gtk-rs/gtk-rs-core) 0.18.4 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gio-sys](https://github.com/gtk-rs/gtk-rs-core) 0.18.1 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [glib](https://github.com/gtk-rs/gtk-rs-core) 0.18.5 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [glib-sys](https://github.com/gtk-rs/gtk-rs-core) 0.18.1 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [glob](https://github.com/rust-lang/glob) 0.3.4 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | Windows, Linux | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [gobject-sys](https://github.com/gtk-rs/gtk-rs-core) 0.18.0 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gtk](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [gtk-sys](https://github.com/gtk-rs/gtk3-rs) 0.18.2 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [h2](https://github.com/hyperium/h2) 0.4.21 | MIT | Copyright (c) 2017 h2 authors | All | [76](OPEN-SOURCE-LICENCES.txt#L3887) |
| [hash32](https://github.com/japaric/hash32) 0.3.1 | MIT OR Apache-2.0 | Copyright (c) 2018 Jorge Aparicio | Android | [77](OPEN-SOURCE-LICENCES.txt#L3918) |
| [hashbrown](https://github.com/rust-lang/hashbrown) 0.17.2 | MIT OR Apache-2.0 | Copyright (c) 2016 Amanieu d'Antras | All | [78](OPEN-SOURCE-LICENCES.txt#L3949) |
| [hashlink](https://github.com/djc/hashlink) 0.12.3 | MIT OR Apache-2.0 |  | All | [79](OPEN-SOURCE-LICENCES.txt#L3980) |
| [heapless](https://github.com/rust-embedded/heapless) 0.8.0 | MIT OR Apache-2.0 | Copyright (c) 2017 Jorge Aparicio | Android | [80](OPEN-SOURCE-LICENCES.txt#L4012) |
| [heck](https://github.com/withoutboats/heck) 0.5.0 | MIT OR Apache-2.0 | Copyright (c) 2015 The Rust Project Developers | Android | [75](OPEN-SOURCE-LICENCES.txt#L3856) |
| [hex](https://github.com/KokaKiwi/rust-hex) 0.4.3 | MIT OR Apache-2.0 | Copyright (c) 2013-2014 The Rust Project Developers.; Copyright (c) 2015-2020 The rust-hex Developers | Linux | [81](OPEN-SOURCE-LICENCES.txt#L4043) |
| [hickory-proto](https://github.com/hickory-dns/hickory-dns) 0.26.4 | MIT OR Apache-2.0 | Copyright (c) 2015 The Hickory DNS Developers; Copyright (c) 2017 Google LLC. | All | [82](OPEN-SOURCE-LICENCES.txt#L4069) |
| [hmac](https://github.com/RustCrypto/MACs) 0.12.1 | MIT OR Apache-2.0 | Copyright (c) 2017 Artyom Pavlov | All | [52](OPEN-SOURCE-LICENCES.txt#L2872) |
| [http](https://github.com/hyperium/http) 1.6.0 | MIT OR Apache-2.0 | Copyright 2017 http-rs authors; Copyright (c) 2017 http-rs authors | All | [83](OPEN-SOURCE-LICENCES.txt#L4095) |
| [http-body](https://github.com/hyperium/http-body) 1.1.0 | MIT | Copyright (c) 2019-2026 Sean McArthur & Hyper Contributors | All | [84](OPEN-SOURCE-LICENCES.txt#L4126) |
| [http-body-util](https://github.com/hyperium/http-body) 0.1.5 | MIT | Copyright (c) 2019-2026 Sean McArthur & Hyper Contributors | All | [84](OPEN-SOURCE-LICENCES.txt#L4126) |
| [httparse](https://github.com/seanmonstar/httparse) 1.10.1 | MIT OR Apache-2.0 | Copyright (c) 2015-2025 Sean McArthur | All | [85](OPEN-SOURCE-LICENCES.txt#L4157) |
| [httpdate](https://github.com/pyfisch/httpdate) 1.0.3 | MIT OR Apache-2.0 | Copyright (c) 2016 Pyfisch | All | [86](OPEN-SOURCE-LICENCES.txt#L4182) |
| [hyper](https://github.com/hyperium/hyper) 1.13.1 | MIT | Copyright (c) 2014-2026 Sean McArthur | All | [87](OPEN-SOURCE-LICENCES.txt#L4207) |
| [hyper-rustls](https://github.com/rustls/hyper-rustls) 0.27.10 | Apache-2.0 OR ISC OR MIT | Copyright (c) 2016, Joseph Birr-Pixton &lt;jpixton@gmail.com>; Copyright (c) 2016 Joseph Birr-Pixton &lt;jpixton@gmail.com> | All | [88](OPEN-SOURCE-LICENCES.txt#L4232) |
| [hyper-util](https://github.com/hyperium/hyper-util) 0.1.22 | MIT | Copyright (c) 2023-2025 Sean McArthur | All | [89](OPEN-SOURCE-LICENCES.txt#L4263) |
| [iana-time-zone](https://github.com/strawlab/iana-time-zone) 0.1.65 | MIT OR Apache-2.0 | Copyright 2020 Andrew Straw; Copyright (c) 2020 Andrew D. Straw | Android, Mac, Linux | [90](OPEN-SOURCE-LICENCES.txt#L4288) |
| [icu\_collections](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_locale\_core](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_normalizer](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_normalizer\_data](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_properties](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_properties\_data](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [icu\_provider](https://github.com/unicode-org/icu4x) 2.4.0 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [idna](https://github.com/servo/rust-url/) 1.1.0 | MIT OR Apache-2.0 | Copyright (c) 2013-2025 The rust-url developers | All | [92](OPEN-SOURCE-LICENCES.txt#L4371) |
| [idna\_adapter](https://github.com/hsivonen/idna_adapter) 1.2.2 | Apache-2.0 OR MIT | Copyright (c) The rust-url developers | All | [93](OPEN-SOURCE-LICENCES.txt#L4402) |
| [indexmap](https://github.com/indexmap-rs/indexmap) 2.15.0 | Apache-2.0 OR MIT | Copyright (c) 2016--2017 | All | [94](OPEN-SOURCE-LICENCES.txt#L4433) |
| [infer](https://github.com/bojand/infer) 0.22.0 | MIT | Copyright (c) 2019 Bojan | Windows, Linux | [95](OPEN-SOURCE-LICENCES.txt#L4464) |
| [inout](https://github.com/RustCrypto/utils) 0.1.4 | MIT OR Apache-2.0 | Copyright (c) 2022 The RustCrypto Project Developers; Copyright (c) 2022 Artyom Pavlov | All | [96](OPEN-SOURCE-LICENCES.txt#L4491) |
| [ipnet](https://github.com/krisprice/ipnet) 2.12.3 | MIT OR Apache-2.0 | Copyright 2017 Juniper Networks, Inc. | All | [97](OPEN-SOURCE-LICENCES.txt#L4523) |
| [itoa](https://github.com/dtolnay/itoa) 1.0.19 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [javascriptcore-rs](https://github.com/tauri-apps/javascriptcore-rs) 1.1.2 | MIT | Copyright (c) 2013-2021, The Gtk-rs Project Developers.; Copyright (c) 2021, Tauri Programme within The Commons Conservancy. | Linux | [98](OPEN-SOURCE-LICENCES.txt#L4536) |
| [javascriptcore-rs-sys](https://github.com/tauri-apps/javascriptcore-rs) 1.1.1 | MIT | Copyright (c) 2013-2017, The Gtk-rs Project Developers. | Linux | [99](OPEN-SOURCE-LICENCES.txt#L4564) |
| [jni](https://github.com/jni-rs/jni-rs) 0.22.4 | MIT OR Apache-2.0 |  | Android | [100](OPEN-SOURCE-LICENCES.txt#L4591) |
| [jni-sys](https://github.com/jni-rs/jni-sys) 0.4.1 | MIT OR Apache-2.0 | Copyright (c) 2015 The rust-jni-sys Developers | Android | [101](OPEN-SOURCE-LICENCES.txt#L4618) |
| [json-patch](https://github.com/idubrov/json-patch) 4.2.0 | MIT/Apache-2.0 | Copyright (c) 2017 Ivan Dubrov | Windows, Linux | [102](OPEN-SOURCE-LICENCES.txt#L4643) |
| [jsonptr](https://github.com/chanced/jsonptr) 0.7.1 | MIT OR Apache-2.0 | Copyright 2024 Chance Dinkins; Copyright (c) 2022 Chance Dinkins | Windows, Linux | [103](OPEN-SOURCE-LICENCES.txt#L4670) |
| [keyboard-types](https://github.com/rust-windowing/keyboard-types) 0.8.3 | MIT OR Apache-2.0 | Copyright (c) 2017 Pyfisch | Windows, Linux | [104](OPEN-SOURCE-LICENCES.txt#L4697) |
| [ksni](https://github.com/iovxw/ksni) 0.3.9 | Unlicense |  | Linux | [105](OPEN-SOURCE-LICENCES.txt#L4722) |
| [lazy\_static](https://github.com/rust-lang-nursery/lazy-static.rs) 1.5.1 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [libc](https://github.com/rust-lang/libc) 0.2.191 | MIT OR Apache-2.0 | Copyright (c) The Rust Project Developers | All | [106](OPEN-SOURCE-LICENCES.txt#L4752) |
| [libsqlite3-sys](https://github.com/rusqlite/rusqlite) 0.40.0 | MIT | Copyright (c) 2014 The rusqlite developers | All | [108](OPEN-SOURCE-LICENCES.txt#L4810) |
| [linux-raw-sys](https://github.com/sunfishcode/linux-raw-sys) 0.12.1 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT |  | Android, Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) [109](OPEN-SOURCE-LICENCES.txt#L4835) |
| [litemap](https://github.com/unicode-org/icu4x) 0.8.3 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [lock\_api](https://github.com/Amanieu/parking_lot) 0.4.14 | MIT OR Apache-2.0 | Copyright (c) 2016 The Rust Project Developers | All | [110](OPEN-SOURCE-LICENCES.txt#L4870) |
| [log](https://github.com/rust-lang/log) 0.4.35 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | All | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [lru](https://github.com/jeromefroe/lru-rs.git) 0.18.5 | MIT | Copyright (c) 2016 Jerome Froelich | All | [111](OPEN-SOURCE-LICENCES.txt#L4901) |
| [lru-slab](https://github.com/Ralith/lru-slab) 0.1.3 | MIT OR Apache-2.0 OR Zlib | Copyright (c) 2024 The lru-slab Developers | All | [112](OPEN-SOURCE-LICENCES.txt#L4928) |
| [managed](https://github.com/m-labs/rust-managed.git) 0.8.0 | 0BSD | Copyright (C) 2017 whitequark@whitequark.org | Android | [114](OPEN-SOURCE-LICENCES.txt#L5091) |
| [matchit](https://github.com/ibraheemdev/matchit) 0.8.4 | MIT AND BSD-3-Clause | Copyright (c) 2022 Ibraheem Ahmed; Copyright (c) 2013, Julien Schmidt | Mac, Windows, Linux | [115](OPEN-SOURCE-LICENCES.txt#L5109) [116](OPEN-SOURCE-LICENCES.txt#L5136) |
| [memchr](https://github.com/BurntSushi/memchr) 2.8.4 | Unlicense OR MIT | Copyright (c) 2015 Andrew Gallant | All | [5](OPEN-SOURCE-LICENCES.txt#L130) |
| [memoffset](https://github.com/Gilnaa/memoffset) 0.9.1 | MIT | Copyright (c) 2017 Gilad Naaman | Linux | [118](OPEN-SOURCE-LICENCES.txt#L5383) |
| [mime](https://github.com/hyperium/mime) 0.3.18 | MIT OR Apache-2.0 | Copyright (c) 2014 Sean McArthur | Mac, Windows, Linux | [119](OPEN-SOURCE-LICENCES.txt#L5408) |
| [minimal-lexical](https://github.com/Alexhuszagh/minimal-lexical) 0.2.1 | MIT/Apache-2.0 | Copyright (c) 2009 The Go Authors. All rights reserved. | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [mio](https://github.com/tokio-rs/mio) 1.2.6 | MIT | Copyright (c) 2014 Carl Lerche and other MIO contributors | All | [122](OPEN-SOURCE-LICENCES.txt#L5709) |
| [muda](https://github.com/tauri-apps/muda) 0.20.0 | Apache-2.0 OR MIT | Copyright (c) 2022-2022 Tauri Programme within The Commons Conservancy | Windows, Linux | [123](OPEN-SOURCE-LICENCES.txt#L5734) |
| [nom](https://github.com/Geal/nom) 7.1.3 | MIT | Copyright (c) 2014-2019 Geoffroy Couprie | All | [124](OPEN-SOURCE-LICENCES.txt#L5761) |
| [num-bigint](https://github.com/rust-num/num-bigint) 0.4.8 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | All | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [num-conv](https://github.com/jhpratt/num-conv) 0.2.2 | MIT OR Apache-2.0 | Copyright (c) Jacob Pratt | All | [125](OPEN-SOURCE-LICENCES.txt#L5787) |
| [num-integer](https://github.com/rust-num/num-integer) 0.1.47 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | All | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [num-traits](https://github.com/rust-num/num-traits) 0.2.19 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | All | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [oid-registry](https://github.com/rusticata/oid-registry.git) 0.8.1 | MIT OR Apache-2.0 | Copyright (c) 2017 Pierre Chifflier | All | [12](OPEN-SOURCE-LICENCES.txt#L765) |
| [once\_cell](https://github.com/matklad/once_cell) 1.21.4 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [opaque-debug](https://github.com/RustCrypto/utils) 0.3.1 | MIT OR Apache-2.0 | Copyright (c) 2018-2024 The RustCrypto Project Developers | All | [127](OPEN-SOURCE-LICENCES.txt#L5843) |
| [openssl-probe](https://github.com/rustls/openssl-probe) 0.2.2 | MIT OR Apache-2.0 | Copyright (c) 2014 Alex Crichton | Linux | [33](OPEN-SOURCE-LICENCES.txt#L2058) |
| [option-ext](https://github.com/soc/option-ext.git) 0.2.0 | MPL-2.0 |  | Windows, Linux | [128](OPEN-SOURCE-LICENCES.txt#L5874) |
| [ordered-stream](https://github.com/danieldg/ordered-stream) 0.2.0 | MIT OR Apache-2.0 |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [pango](https://github.com/gtk-rs/gtk-rs-core) 0.18.3 | MIT |  | Linux | [14](OPEN-SOURCE-LICENCES.txt#L823) [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [pango-sys](https://github.com/gtk-rs/gtk-rs-core) 0.18.0 | MIT |  | Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [parking](https://github.com/smol-rs/parking) 2.2.1 | Apache-2.0 OR MIT | Copyright 2014-2020 The Rust Project Developers | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [parking\_lot](https://github.com/Amanieu/parking_lot) 0.12.5 | MIT OR Apache-2.0 | Copyright (c) 2016 The Rust Project Developers | All | [110](OPEN-SOURCE-LICENCES.txt#L4870) |
| [parking\_lot\_core](https://github.com/Amanieu/parking_lot) 0.9.12 | MIT OR Apache-2.0 | Copyright (c) 2016 The Rust Project Developers | All | [110](OPEN-SOURCE-LICENCES.txt#L4870) |
| [password-hash](https://github.com/RustCrypto/traits/tree/master/password-hash) 0.5.0 | MIT OR Apache-2.0 | Copyright (c) 2020-2023 RustCrypto Developers | All | [129](OPEN-SOURCE-LICENCES.txt#L6253) |
| [percent-encoding](https://github.com/servo/rust-url/) 2.3.2 | MIT OR Apache-2.0 | Copyright (c) 2013-2025 The rust-url developers | All | [92](OPEN-SOURCE-LICENCES.txt#L4371) |
| [phf](https://github.com/rust-phf/rust-phf) 0.13.1 | MIT | Copyright (c) 2014-2022 Steven Fackler, Yuki Okushi | Windows, Linux | [130](OPEN-SOURCE-LICENCES.txt#L6284) |
| [phf\_shared](https://github.com/rust-phf/rust-phf) 0.13.1 | MIT | Copyright (c) 2014-2022 Steven Fackler, Yuki Okushi | Windows, Linux | [130](OPEN-SOURCE-LICENCES.txt#L6284) |
| [pin-project-lite](https://github.com/taiki-e/pin-project-lite) 0.2.19 | Apache-2.0 OR MIT |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [plist](https://github.com/ebarnard/rust-plist/) 1.10.5 | MIT | Copyright (c) 2015 Edward Barnard | Windows, Linux | [131](OPEN-SOURCE-LICENCES.txt#L6310) |
| [poly1305](https://github.com/RustCrypto/universal-hashes) 0.8.0 | Apache-2.0 OR MIT | Copyright (c) 2015-2019 RustCrypto Developers | All | [132](OPEN-SOURCE-LICENCES.txt#L6335) |
| [polyval](https://github.com/RustCrypto/universal-hashes) 0.6.2 | Apache-2.0 OR MIT | Copyright (c) 2019-2023 RustCrypto Developers | All | [133](OPEN-SOURCE-LICENCES.txt#L6366) |
| [portable-atomic](https://github.com/taiki-e/portable-atomic) 1.15.0 | Apache-2.0 OR MIT |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [potential\_utf](https://github.com/unicode-org/icu4x) 0.1.6 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [powerfmt](https://github.com/jhpratt/powerfmt) 0.2.1 | MIT OR Apache-2.0 | Copyright 2023 Jacob Pratt et al.; Copyright (c) 2023 Jacob Pratt et al. | All | [134](OPEN-SOURCE-LICENCES.txt#L6397) |
| [proc-macro2](https://github.com/dtolnay/proc-macro2) 1.0.107 | MIT OR Apache-2.0 |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [quick-xml](https://github.com/tafia/quick-xml) 0.42.0 | MIT | Copyright (c) 2016 Johann Tuffe | Windows, Linux | [137](OPEN-SOURCE-LICENCES.txt#L6812) |
| [quinn](https://github.com/quinn-rs/quinn) 0.11.12 | MIT OR Apache-2.0 | Copyright (c) 2018 The quinn Developers | All | [138](OPEN-SOURCE-LICENCES.txt#L6841) |
| [quinn-proto](https://github.com/quinn-rs/quinn) 0.11.19 | MIT OR Apache-2.0 | Copyright (c) 2018 The quinn Developers | All | [138](OPEN-SOURCE-LICENCES.txt#L6841) |
| [quinn-udp](https://github.com/quinn-rs/quinn) 0.5.16 | MIT OR Apache-2.0 | Copyright (c) 2018 The quinn Developers | All | [138](OPEN-SOURCE-LICENCES.txt#L6841) |
| [quote](https://github.com/dtolnay/quote) 1.0.47 | MIT OR Apache-2.0 |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [rand](https://github.com/rust-random/rand) 0.10.5 | MIT OR Apache-2.0 | Copyright 2018 Developers of the Rand project; Copyright (c) 2014 The Rust Project Developers | All | [139](OPEN-SOURCE-LICENCES.txt#L6854) [140](OPEN-SOURCE-LICENCES.txt#L6886) |
| [rand\_core](https://github.com/rust-random/rand_core) 0.10.1 | MIT OR Apache-2.0 | Copyright (c) 2018-2026 The Rand Project Developers | All | [141](OPEN-SOURCE-LICENCES.txt#L6904) [142](OPEN-SOURCE-LICENCES.txt#L6935) |
| [rand\_core](https://github.com/rust-random/rand) 0.6.4 | MIT OR Apache-2.0 | Copyright 2018 Developers of the Rand project; Copyright (c) 2014 The Rust Project Developers | All | [139](OPEN-SOURCE-LICENCES.txt#L6854) [143](OPEN-SOURCE-LICENCES.txt#L6950) |
| [rand\_pcg](https://github.com/rust-random/rngs) 0.10.3 | MIT OR Apache-2.0 | Copyright (c) 2014-2017 Melissa O'Neill and PCG Project contributors; Copyright 2018 Developers of the Rand project | All | [144](OPEN-SOURCE-LICENCES.txt#L6968) [143](OPEN-SOURCE-LICENCES.txt#L6950) |
| [raw-window-handle](https://github.com/rust-windowing/raw-window-handle) 0.6.2 | MIT OR Apache-2.0 OR Zlib | Copyright (c) 2019 Osspial; Copyright (c) 2020 Osspial | Windows, Linux | [145](OPEN-SOURCE-LICENCES.txt#L7000) |
| [regex](https://github.com/rust-lang/regex) 1.13.2 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | Windows, Linux | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [regex-automata](https://github.com/rust-lang/regex) 0.4.19 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | Windows, Linux | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [regex-syntax](https://github.com/rust-lang/regex) 0.8.12 | MIT OR Apache-2.0 | Copyright (c) 2014 The Rust Project Developers | Windows, Linux | [24](OPEN-SOURCE-LICENCES.txt#L1574) |
| [reqwest](https://github.com/seanmonstar/reqwest) 0.13.5 | MIT OR Apache-2.0 | Copyright 2016 Sean McArthur; Copyright (c) 2016-2026 Sean McArthur | All | [146](OPEN-SOURCE-LICENCES.txt#L7027) |
| [ring](https://github.com/briansmith/ring) 0.17.14 | Apache-2.0 AND ISC | Copyright (c) 2009 The Go Authors. All rights reserved.; Copyright 2015 The Chromium Authors. All rights reserved.; Copyright 2015-2025 Brian Smith. | All | [27](OPEN-SOURCE-LICENCES.txt#L1668) [28](OPEN-SOURCE-LICENCES.txt#L1683) [29](OPEN-SOURCE-LICENCES.txt#L1960) [30](OPEN-SOURCE-LICENCES.txt#L1979) |
| [rusqlite](https://github.com/rusqlite/rusqlite) 0.43.0 | MIT | Copyright (c) 2014 The rusqlite developers | All | [108](OPEN-SOURCE-LICENCES.txt#L4810) |
| [rustc-hash](https://github.com/rust-lang/rustc-hash) 2.1.4 | Apache-2.0 OR MIT |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [rusticata-macros](https://github.com/rusticata/rusticata-macros.git) 4.1.0 | MIT/Apache-2.0 | Copyright (c) 2017 Pierre Chifflier | All | [12](OPEN-SOURCE-LICENCES.txt#L765) |
| [rustix](https://github.com/bytecodealliance/rustix) 1.1.6 | Apache-2.0 WITH LLVM-exception OR Apache-2.0 OR MIT |  | Android, Mac, Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) [149](OPEN-SOURCE-LICENCES.txt#L7123) |
| [rustls](https://github.com/rustls/rustls) 0.23.49 | Apache-2.0 OR ISC OR MIT | Copyright (c) 2016, Joseph Birr-Pixton &lt;jpixton@gmail.com>; Copyright (c) 2016 Joseph Birr-Pixton &lt;jpixton@gmail.com> | All | [88](OPEN-SOURCE-LICENCES.txt#L4232) |
| [rustls-native-certs](https://github.com/rustls/rustls-native-certs) 0.8.5 | Apache-2.0 OR ISC OR MIT | Copyright (c) 2016, Joseph Birr-Pixton &lt;jpixton@gmail.com>; Copyright (c) 2016 Joseph Birr-Pixton &lt;jpixton@gmail.com> | Linux | [88](OPEN-SOURCE-LICENCES.txt#L4232) |
| [rustls-pki-types](https://github.com/rustls/pki-types) 1.16.0 | MIT OR Apache-2.0 | Copyright 2023 Dirkjan Ochtman; Copyright (c) 2023 Dirkjan Ochtman &lt;dirkjan@ochtman.nl> | All | [150](OPEN-SOURCE-LICENCES.txt#L7158) |
| [rustls-platform-verifier](https://github.com/rustls/rustls-platform-verifier) 0.7.1 | MIT OR Apache-2.0 | Copyright (c) 2022 1Password | All | [151](OPEN-SOURCE-LICENCES.txt#L7189) |
| [rustls-platform-verifier-android](https://github.com/rustls/rustls-platform-verifier) 0.2.0 | MIT OR Apache-2.0 |  | Android | [151](OPEN-SOURCE-LICENCES.txt#L7189) |
| [rustls-webpki](https://github.com/rustls/webpki) 0.103.17 | ISC | Copyright 2015 Brian Smith. | All | [152](OPEN-SOURCE-LICENCES.txt#L7216) |
| [salsa20](https://github.com/RustCrypto/stream-ciphers) 0.10.2 | MIT OR Apache-2.0 | Copyright (c) 2019 Eric McCorkle | All | [153](OPEN-SOURCE-LICENCES.txt#L7241) |
| [same-file](https://github.com/BurntSushi/same-file) 1.0.6 | Unlicense/MIT | Copyright (c) 2017 Andrew Gallant | Windows, Linux | [154](OPEN-SOURCE-LICENCES.txt#L7272) |
| [scopeguard](https://github.com/bluss/scopeguard) 1.2.0 | MIT OR Apache-2.0 | Copyright (c) 2016-2019 Ulrik Sverdrup "bluss" and scopeguard developers | All | [155](OPEN-SOURCE-LICENCES.txt#L7299) |
| [security-framework](https://github.com/kornelski/rust-security-framework) 3.7.0 | MIT OR Apache-2.0 | Copyright (c) 2015 Steven Fackler | Mac | [156](OPEN-SOURCE-LICENCES.txt#L7330) |
| [security-framework-sys](https://github.com/kornelski/rust-security-framework) 2.17.0 | MIT OR Apache-2.0 | Copyright (c) 2015 Steven Fackler | Mac | [156](OPEN-SOURCE-LICENCES.txt#L7330) |
| [semver](https://github.com/dtolnay/semver) 1.0.28 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [serde](https://github.com/serde-rs/serde) 1.0.230 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [serde-untagged](https://github.com/dtolnay/serde-untagged) 0.1.9 | MIT OR Apache-2.0 |  | Windows, Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [serde\_core](https://github.com/serde-rs/serde) 1.0.230 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [serde\_json](https://github.com/serde-rs/json) 1.0.157 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [serde\_spanned](https://github.com/toml-rs/toml) 1.1.3 | MIT OR Apache-2.0 | Copyright (c) Individual contributors | Windows, Linux | [157](OPEN-SOURCE-LICENCES.txt#L7356) |
| [serde\_with](https://github.com/jonasbb/serde_with/) 3.25.0 | MIT OR Apache-2.0 | Copyright (c) 2015 | Windows, Linux | [158](OPEN-SOURCE-LICENCES.txt#L7381) |
| [serialize-to-javascript](https://github.com/chippers/serialize-to-javascript) 0.1.2 | MIT OR Apache-2.0 | Copyright (c) 2021 Chip Reed | Windows, Linux | [159](OPEN-SOURCE-LICENCES.txt#L7412) |
| [sha2](https://github.com/RustCrypto/hashes) 0.10.9 | MIT OR Apache-2.0 | Copyright (c) 2006-2009 Graydon Hoare; Copyright (c) 2009-2013 Mozilla Foundation; Copyright (c) 2016 Artyom Pavlov | All | [160](OPEN-SOURCE-LICENCES.txt#L7439) |
| [signal-hook-registry](https://github.com/vorner/signal-hook) 1.4.9 | MIT OR Apache-2.0 | Copyright (c) 2017 tokio-jsonrpc developers | Android, Mac, Linux | [161](OPEN-SOURCE-LICENCES.txt#L7472) |
| [signature](https://github.com/RustCrypto/traits/tree/master/signature) 2.2.0 | Apache-2.0 OR MIT | Copyright (c) 2018-2023 RustCrypto Developers | All | [58](OPEN-SOURCE-LICENCES.txt#L3348) |
| [simd\_cesu8](https://github.com/seancroach/simd_cesu8) 1.2.1 | Apache-2.0 OR MIT |  | Android | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [simdutf8](https://github.com/rusticstuff/simdutf8) 0.1.5 | MIT OR Apache-2.0 |  | Android | [162](OPEN-SOURCE-LICENCES.txt#L7503) |
| [siphasher](https://github.com/jedisct1/rust-siphash) 1.0.5 | MIT OR Apache-2.0 | Copyright 2012-2016 The Rust Project Developers.; Copyright 2016-2026 Frank Denis. | Windows, Linux | [15](OPEN-SOURCE-LICENCES.txt#L843) |
| [slab](https://github.com/tokio-rs/slab) 0.4.12 | MIT | Copyright (c) 2019 Carl Lerche | All | [163](OPEN-SOURCE-LICENCES.txt#L7528) |
| [smallvec](https://github.com/smallvec/smallvec) 1.16.6 | MIT OR Apache-2.0 | Copyright (c) 2018 The Servo Project Developers | All | [164](OPEN-SOURCE-LICENCES.txt#L7559) |
| [smoltcp](https://github.com/smoltcp-rs/smoltcp.git) 0.12.0 | 0BSD | Copyright (C) smoltcp contributors | Android | [165](OPEN-SOURCE-LICENCES.txt#L7590) |
| [socket2](https://github.com/rust-lang/socket2) 0.6.7 | MIT OR Apache-2.0 | Copyright (c) 2014 Alex Crichton | All | [33](OPEN-SOURCE-LICENCES.txt#L2058) |
| [softbuffer](https://github.com/rust-windowing/softbuffer) 0.4.8 | MIT OR Apache-2.0 | Copyright 2022 Kirill Chibisov | Windows | [166](OPEN-SOURCE-LICENCES.txt#L7608) |
| [soup3](https://gitlab.gnome.org/World/Rust/soup3-rs) 0.5.0 | MIT | Copyright (c) 2013-2017, The Gtk-rs Project Developers. | Linux | [99](OPEN-SOURCE-LICENCES.txt#L4564) |
| [soup3-sys](https://gitlab.gnome.org/World/Rust/soup3-rs) 0.5.0 | MIT | Copyright (c) 2013-2017, The Gtk-rs Project Developers. | Linux | [99](OPEN-SOURCE-LICENCES.txt#L4564) |
| [stable\_deref\_trait](https://github.com/storyyeller/stable_deref_trait) 1.2.1 | MIT OR Apache-2.0 | Copyright (c) 2017 Robert Grosse | All | [167](OPEN-SOURCE-LICENCES.txt#L7633) |
| [static\_assertions](https://github.com/nvzqz/static-assertions-rs) 1.1.0 | MIT OR Apache-2.0 | Copyright (c) 2017 Nikolai Vazquez | Android | [168](OPEN-SOURCE-LICENCES.txt#L7664) |
| [subtle](https://github.com/dalek-cryptography/subtle) 2.6.1 | BSD-3-Clause | Copyright (c) 2016-2017 Isis Agora Lovecruft, Henry de Valence. All rights reserved.; Copyright (c) 2016-2024 Isis Agora Lovecruft. All rights reserved. | All | [169](OPEN-SOURCE-LICENCES.txt#L7691) |
| [syn](https://github.com/dtolnay/syn) 3.0.10 | MIT OR Apache-2.0 |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [sync\_wrapper](https://github.com/Actyx/sync_wrapper) 1.0.3 | Apache-2.0 |  | All | [170](OPEN-SOURCE-LICENCES.txt#L7726) |
| [tao](https://github.com/tauri-apps/tao) 0.37.3 | Apache-2.0 |  | Windows, Linux | [55](OPEN-SOURCE-LICENCES.txt#L2957) [171](OPEN-SOURCE-LICENCES.txt#L7908) |
| [tauri](https://github.com/tauri-apps/tauri) 2.12.7 | Apache-2.0 OR MIT | Copyright (c) 2017 - Present Tauri Apps Contributors | Windows, Linux | [172](OPEN-SOURCE-LICENCES.txt#L7932) |
| [tauri-runtime](https://github.com/tauri-apps/tauri) 2.12.4 | Apache-2.0 OR MIT | Copyright (c) 2017 - Present Tauri Apps Contributors | Windows, Linux | [172](OPEN-SOURCE-LICENCES.txt#L7932) |
| [tauri-runtime-wry](https://github.com/tauri-apps/tauri) 2.12.5 | Apache-2.0 OR MIT | Copyright (c) 2017 - Present Tauri Apps Contributors | Windows, Linux | [172](OPEN-SOURCE-LICENCES.txt#L7932) |
| [tauri-utils](https://github.com/tauri-apps/tauri) 2.10.4 | Apache-2.0 OR MIT | Copyright (c) 2017 - Present Tauri Apps Contributors | Windows, Linux | [172](OPEN-SOURCE-LICENCES.txt#L7932) |
| [tempfile](https://github.com/Stebalien/tempfile) 3.27.0 | MIT OR Apache-2.0 | Copyright (c) 2015 Steven Allen | All | [173](OPEN-SOURCE-LICENCES.txt#L7959) |
| [thiserror](https://github.com/dtolnay/thiserror) 1.0.69 | MIT OR Apache-2.0 |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [thiserror](https://github.com/dtolnay/thiserror) 2.0.21 | MIT OR Apache-2.0 |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [time](https://github.com/time-rs/time) 0.3.55 | MIT OR Apache-2.0 | Copyright (c) Jacob Pratt et al. | All | [174](OPEN-SOURCE-LICENCES.txt#L7990) |
| [time-core](https://github.com/time-rs/time) 0.1.9 | MIT OR Apache-2.0 | Copyright (c) Jacob Pratt et al. | All | [174](OPEN-SOURCE-LICENCES.txt#L7990) |
| [tinystr](https://github.com/unicode-org/icu4x) 0.8.5 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [tinyvec](https://github.com/Lokathor/tinyvec) 1.13.3 | Zlib OR Apache-2.0 OR MIT | Copyright (c) 2019 Daniel "Lokathor" Gee. | All | [47](OPEN-SOURCE-LICENCES.txt#L2705) |
| [tokio](https://github.com/tokio-rs/tokio) 1.54.2 | MIT | Copyright (c) Tokio Contributors | All | [175](OPEN-SOURCE-LICENCES.txt#L8015) |
| [tokio-rustls](https://github.com/rustls/tokio-rustls) 0.26.6 | MIT OR Apache-2.0 | Copyright 2017 quininer kel; Copyright (c) 2017 quininer kel | All | [176](OPEN-SOURCE-LICENCES.txt#L8042) |
| [tokio-util](https://github.com/tokio-rs/tokio) 0.7.20 | MIT | Copyright (c) Tokio Contributors | All | [175](OPEN-SOURCE-LICENCES.txt#L8015) |
| [toml](https://github.com/toml-rs/toml) 1.2.3+spec-1.1.0 | MIT OR Apache-2.0 | Copyright (c) Individual contributors | Windows, Linux | [157](OPEN-SOURCE-LICENCES.txt#L7356) |
| [toml\_datetime](https://github.com/toml-rs/toml) 1.1.3+spec-1.1.0 | MIT OR Apache-2.0 | Copyright (c) Individual contributors | Windows, Linux | [157](OPEN-SOURCE-LICENCES.txt#L7356) |
| [toml\_parser](https://github.com/toml-rs/toml) 1.1.7+spec-1.1.0 | MIT OR Apache-2.0 | Copyright (c) Individual contributors | Windows, Linux | [157](OPEN-SOURCE-LICENCES.txt#L7356) |
| [toml\_writer](https://github.com/toml-rs/toml) 1.2.0+spec-1.1.0 | MIT OR Apache-2.0 | Copyright (c) Individual contributors | Windows, Linux | [157](OPEN-SOURCE-LICENCES.txt#L7356) |
| [tower](https://github.com/tower-rs/tower) 0.5.3 | MIT | Copyright (c) 2019 Tower Contributors | All | [177](OPEN-SOURCE-LICENCES.txt#L8073) |
| [tower-http](https://github.com/tower-rs/tower-http) 0.6.11 | MIT | Copyright (c) 2019-2021 Tower Contributors | All | [178](OPEN-SOURCE-LICENCES.txt#L8104) |
| [tower-layer](https://github.com/tower-rs/tower) 0.3.3 | MIT | Copyright (c) 2019 Tower Contributors | All | [177](OPEN-SOURCE-LICENCES.txt#L8073) |
| [tower-service](https://github.com/tower-rs/tower) 0.3.3 | MIT | Copyright (c) 2019 Tower Contributors | All | [177](OPEN-SOURCE-LICENCES.txt#L8073) |
| [tracing](https://github.com/tokio-rs/tracing) 0.1.44 | MIT | Copyright (c) 2019 Tokio Contributors | All | [179](OPEN-SOURCE-LICENCES.txt#L8135) |
| [tracing-core](https://github.com/tokio-rs/tracing) 0.1.37 | MIT | Copyright (c) 2019 Tokio Contributors | All | [179](OPEN-SOURCE-LICENCES.txt#L8135) |
| [tray-icon](https://github.com/tauri-apps/tray-icon) 0.25.1 | MIT OR Apache-2.0 | Copyright (c) 2022-2022 Tauri Programme within The Commons Conservancy | Windows | [123](OPEN-SOURCE-LICENCES.txt#L5734) |
| [try-lock](https://github.com/seanmonstar/try-lock) 0.2.5 | MIT | Copyright (c) 2018-2023 Sean McArthur; Copyright (c) 2016 Alex Crichton | All | [180](OPEN-SOURCE-LICENCES.txt#L8166) |
| [typeid](https://github.com/dtolnay/typeid) 1.0.3 | MIT OR Apache-2.0 |  | Windows, Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [typenum](https://github.com/paholg/typenum) 1.20.1 | MIT OR Apache-2.0 | Copyright 2014 Paho Lurie-Gregg; Copyright (c) 2014 Paho Lurie-Gregg | All | [181](OPEN-SOURCE-LICENCES.txt#L8192) |
| [unicode-ident](https://github.com/dtolnay/unicode-ident) 1.0.27 | (MIT OR Apache-2.0) AND Unicode-3.0 | Copyright © 1991-2023 Unicode, Inc. | Linux | [182](OPEN-SOURCE-LICENCES.txt#L8219) [9](OPEN-SOURCE-LICENCES.txt#L674) [183](OPEN-SOURCE-LICENCES.txt#L8401) |
| [unicode-segmentation](https://github.com/unicode-rs/unicode-segmentation) 1.14.0 | MIT OR Apache-2.0 | Copyright (c) 2015 The Rust Project Developers | Windows | [75](OPEN-SOURCE-LICENCES.txt#L3856) [184](OPEN-SOURCE-LICENCES.txt#L8446) |
| [uniffi](https://github.com/mozilla/uniffi-rs) 0.31.2 | MPL-2.0 |  | Android | [136](OPEN-SOURCE-LICENCES.txt#L6433) |
| [uniffi\_core](https://github.com/mozilla/uniffi-rs) 0.31.2 | MPL-2.0 |  | Android | [136](OPEN-SOURCE-LICENCES.txt#L6433) |
| [uniffi\_pipeline](https://github.com/mozilla/uniffi-rs) 0.31.2 | MPL-2.0 |  | Android | [136](OPEN-SOURCE-LICENCES.txt#L6433) |
| [universal-hash](https://github.com/RustCrypto/traits) 0.5.1 | MIT OR Apache-2.0 | Copyright (c) 2019-2020 RustCrypto Developers | All | [185](OPEN-SOURCE-LICENCES.txt#L8459) |
| [untrusted](https://github.com/briansmith/untrusted) 0.9.0 | ISC | Copyright 2015-2016 Brian Smith. | All | [186](OPEN-SOURCE-LICENCES.txt#L8490) |
| [url](https://github.com/servo/rust-url) 2.5.9 | MIT OR Apache-2.0 | Copyright (c) 2013-2025 The rust-url developers | All | [92](OPEN-SOURCE-LICENCES.txt#L4371) |
| [urlpattern](https://github.com/denoland/rust-urlpattern) 0.6.0 | MIT | Copyright (c) 2021 the Deno authors | Windows, Linux | [187](OPEN-SOURCE-LICENCES.txt#L8509) |
| [utf8\_iter](https://github.com/hsivonen/utf8_iter) 1.1.0 | Apache-2.0 OR MIT |  | All | [188](OPEN-SOURCE-LICENCES.txt#L8536) [189](OPEN-SOURCE-LICENCES.txt#L8567) |
| [utf\_types](https://github.com/hsivonen/utf_types) 1.0.0 | Apache-2.0 OR MIT |  | All | [188](OPEN-SOURCE-LICENCES.txt#L8536) [190](OPEN-SOURCE-LICENCES.txt#L8615) |
| [uuid](https://github.com/uuid-rs/uuid) 1.29.3 | Apache-2.0 OR MIT | Copyright (c) 2014 The Rust Project Developers; Copyright (c) 2018 Ashley Mannix, Christopher Armstrong, Dylan DPC, Hunar Roop Kahlon | Windows, Linux | [191](OPEN-SOURCE-LICENCES.txt#L8641) |
| [walkdir](https://github.com/BurntSushi/walkdir) 2.5.1 | Unlicense/MIT | Copyright (c) 2015 Andrew Gallant | Windows, Linux | [5](OPEN-SOURCE-LICENCES.txt#L130) |
| [want](https://github.com/seanmonstar/want) 0.3.2 | MIT | Copyright (c) 2018-2019 Sean McArthur | All | [192](OPEN-SOURCE-LICENCES.txt#L8673) |
| [web-time](https://github.com/daxpedda/web-time) 1.1.0 | MIT OR Apache-2.0 | Copyright 2023 dAxpeDDa; Copyright (c) 2023 dAxpeDDa | Windows, Linux | [193](OPEN-SOURCE-LICENCES.txt#L8698) |
| [webkit2gtk](https://github.com/tauri-apps/webkit2gtk-rs) 2.0.2 | MIT | Copyright (c) 2016 Boucher, Antoni &lt;bouanto@zoho.com>; Copyright (c) 2017-2021, The Gtk-rs Project Developers.; Copyright (c) 2021, Tauri Programme within The Commons Conservancy | Linux | [194](OPEN-SOURCE-LICENCES.txt#L8725) |
| [webkit2gtk-sys](https://github.com/tauri-apps/webkit2gtk-rs) 2.0.2 | MIT | Copyright (c) 2016 Boucher, Antoni &lt;bouanto@zoho.com> | Linux | [195](OPEN-SOURCE-LICENCES.txt#L8751) |
| [webview2-com](https://github.com/wravery/webview2-rs) 0.39.1 | MIT |  | Windows | [196](OPEN-SOURCE-LICENCES.txt#L8775) |
| [webview2-com-sys](https://github.com/wravery/webview2-rs) 0.39.1 | MIT |  | Windows | [196](OPEN-SOURCE-LICENCES.txt#L8775) |
| [widestring](https://github.com/VoidStarKat/widestring-rs) 1.2.1 | MIT OR Apache-2.0 |  | Windows | [162](OPEN-SOURCE-LICENCES.txt#L7503) |
| [winapi-util](https://github.com/BurntSushi/winapi-util) 0.1.11 | Unlicense OR MIT | Copyright (c) 2017 Andrew Gallant | Windows | [154](OPEN-SOURCE-LICENCES.txt#L7272) |
| [window-vibrancy](https://github.com/tauri-apps/tauri-plugin-vibrancy) 0.8.1 | Apache-2.0 OR MIT | Copyright (c) 2020-2022 Tauri Programme within The Commons Conservancy | Windows | [198](OPEN-SOURCE-LICENCES.txt#L8835) |
| [windows](https://github.com/microsoft/windows-rs) 0.62.2 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-collections](https://github.com/microsoft/windows-rs) 0.3.2 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-core](https://github.com/microsoft/windows-rs) 0.62.2 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-future](https://github.com/microsoft/windows-rs) 0.3.2 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-link](https://github.com/microsoft/windows-rs) 0.2.1 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-numerics](https://github.com/microsoft/windows-rs) 0.3.1 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-result](https://github.com/microsoft/windows-rs) 0.4.1 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-service](https://github.com/mullvad/windows-service-rs) 0.8.1 | MIT OR Apache-2.0 | Copyright 2018 Amagicom AB; Copyright (c) 2017 Amagicom AB | Windows | [200](OPEN-SOURCE-LICENCES.txt#L8889) |
| [windows-strings](https://github.com/microsoft/windows-rs) 0.5.1 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-sys](https://github.com/microsoft/windows-rs) 0.52.0 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-sys](https://github.com/microsoft/windows-rs) 0.61.2 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-targets](https://github.com/microsoft/windows-rs) 0.52.6 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-threading](https://github.com/microsoft/windows-rs) 0.2.1 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows-version](https://github.com/microsoft/windows-rs) 0.1.7 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [windows\_aarch64\_gnullvm](https://github.com/microsoft/windows-rs) 0.52.6 | MIT OR Apache-2.0 | Copyright (c) Microsoft Corporation. | Windows | [199](OPEN-SOURCE-LICENCES.txt#L8862) |
| [winnow](https://github.com/winnow-rs/winnow) 1.0.5 | MIT |  | Windows, Linux | [201](OPEN-SOURCE-LICENCES.txt#L8920) |
| [writeable](https://github.com/unicode-org/icu4x) 0.6.4 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [wry](https://github.com/tauri-apps/wry) 0.57.4 | Apache-2.0 OR MIT | Copyright (c) 2020-2023 Ngo Iok Ui & Tauri Programme within The Commons Conservancy | Windows, Linux | [202](OPEN-SOURCE-LICENCES.txt#L8944) |
| [x509-parser](https://github.com/rusticata/x509-parser.git) 0.18.1 | MIT OR Apache-2.0 | Copyright (c) 2017 Pierre Chifflier | All | [12](OPEN-SOURCE-LICENCES.txt#L765) |
| [yoke](https://github.com/unicode-org/icu4x) 0.8.4 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [zbus](https://github.com/z-galaxy/zbus/) 5.19.0 | MIT | Copyright (c) 2024 Zeeshan Ali Khan & zbus contributors | Linux | [203](OPEN-SOURCE-LICENCES.txt#L8971) |
| [zbus\_names](https://github.com/z-galaxy/zbus/) 4.3.5 | MIT | Copyright (c) 2024 Zeeshan Ali Khan & zbus contributors | Linux | [203](OPEN-SOURCE-LICENCES.txt#L8971) |
| [zcheapstr](https://github.com/z-galaxy/zcheapstr/) 1.4.0 | MIT | Copyright (c) 2026 Zeeshan Ali Khan & zcheapstr contributors | Linux | [204](OPEN-SOURCE-LICENCES.txt#L9002) |
| [zerofrom](https://github.com/unicode-org/icu4x) 0.1.8 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [zeroize](https://github.com/RustCrypto/utils) 1.9.2 | Apache-2.0 OR MIT | Copyright (c) 2018-2026 The RustCrypto Project Developers | All | [205](OPEN-SOURCE-LICENCES.txt#L9033) |
| [zerotrie](https://github.com/unicode-org/icu4x) 0.2.5 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [zerovec](https://github.com/unicode-org/icu4x) 0.11.9 | Unicode-3.0 | Copyright © 2020-2024 Unicode, Inc. | All | [91](OPEN-SOURCE-LICENCES.txt#L4319) |
| [zmij](https://github.com/dtolnay/zmij) 1.0.23 | MIT |  | All | [9](OPEN-SOURCE-LICENCES.txt#L674) |
| [zvariant](https://github.com/z-galaxy/zbus/) 5.15.1 | MIT | Copyright (c) 2024 Zeeshan Ali Khan & zbus contributors | Linux | [203](OPEN-SOURCE-LICENCES.txt#L8971) |
| [zvariant\_utils](https://github.com/z-galaxy/zbus/) 4.2.0 | MIT |  | Linux | [9](OPEN-SOURCE-LICENCES.txt#L674) |

</details>

<details><summary><strong>Android libraries (118)</strong></summary>

| Part and source | Licence | Copyright | In ezDNS for | Text |
|---|---|---|---|---|
| [androidx.activity:activity](https://maven.google.com/web/index.html#androidx.activity:activity:1.11.0) 1.11.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.activity:activity-compose](https://maven.google.com/web/index.html#androidx.activity:activity-compose:1.11.0) 1.11.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.activity:activity-ktx](https://maven.google.com/web/index.html#androidx.activity:activity-ktx:1.11.0) 1.11.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.annotation:annotation](https://maven.google.com/web/index.html#androidx.annotation:annotation:1.9.1) 1.9.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.annotation:annotation-experimental](https://maven.google.com/web/index.html#androidx.annotation:annotation-experimental:1.4.1) 1.4.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.annotation:annotation-jvm](https://maven.google.com/web/index.html#androidx.annotation:annotation-jvm:1.9.1) 1.9.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.arch.core:core-common](https://maven.google.com/web/index.html#androidx.arch.core:core-common:2.2.0) 2.2.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.arch.core:core-runtime](https://maven.google.com/web/index.html#androidx.arch.core:core-runtime:2.2.0) 2.2.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.autofill:autofill](https://maven.google.com/web/index.html#androidx.autofill:autofill:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.collection:collection](https://maven.google.com/web/index.html#androidx.collection:collection:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.collection:collection-jvm](https://maven.google.com/web/index.html#androidx.collection:collection-jvm:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.collection:collection-ktx](https://maven.google.com/web/index.html#androidx.collection:collection-ktx:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.animation:animation](https://maven.google.com/web/index.html#androidx.compose.animation:animation:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.animation:animation-android](https://maven.google.com/web/index.html#androidx.compose.animation:animation-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.animation:animation-core](https://maven.google.com/web/index.html#androidx.compose.animation:animation-core:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.animation:animation-core-android](https://maven.google.com/web/index.html#androidx.compose.animation:animation-core-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.foundation:foundation](https://maven.google.com/web/index.html#androidx.compose.foundation:foundation:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.foundation:foundation-android](https://maven.google.com/web/index.html#androidx.compose.foundation:foundation-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.foundation:foundation-layout](https://maven.google.com/web/index.html#androidx.compose.foundation:foundation-layout:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.foundation:foundation-layout-android](https://maven.google.com/web/index.html#androidx.compose.foundation:foundation-layout-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.material3:material3](https://maven.google.com/web/index.html#androidx.compose.material3:material3:1.4.0) 1.4.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.material3:material3-android](https://maven.google.com/web/index.html#androidx.compose.material3:material3-android:1.4.0) 1.4.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.material:material-ripple](https://maven.google.com/web/index.html#androidx.compose.material:material-ripple:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.material:material-ripple-android](https://maven.google.com/web/index.html#androidx.compose.material:material-ripple-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-android](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-annotation](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-annotation:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-annotation-android](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-annotation-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-retain](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-retain:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-retain-android](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-retain-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-saveable](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-saveable:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.runtime:runtime-saveable-android](https://maven.google.com/web/index.html#androidx.compose.runtime:runtime-saveable-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui](https://maven.google.com/web/index.html#androidx.compose.ui:ui:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-geometry](https://maven.google.com/web/index.html#androidx.compose.ui:ui-geometry:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-geometry-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-geometry-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-graphics](https://maven.google.com/web/index.html#androidx.compose.ui:ui-graphics:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-graphics-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-graphics-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-text](https://maven.google.com/web/index.html#androidx.compose.ui:ui-text:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-text-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-text-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-unit](https://maven.google.com/web/index.html#androidx.compose.ui:ui-unit:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-unit-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-unit-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-util](https://maven.google.com/web/index.html#androidx.compose.ui:ui-util:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.compose.ui:ui-util-android](https://maven.google.com/web/index.html#androidx.compose.ui:ui-util-android:1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.concurrent:concurrent-futures](https://maven.google.com/web/index.html#androidx.concurrent:concurrent-futures:1.1.0) 1.1.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.concurrent:concurrent-futures-ktx](https://maven.google.com/web/index.html#androidx.concurrent:concurrent-futures-ktx:1.1.0) 1.1.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.core:core](https://maven.google.com/web/index.html#androidx.core:core:1.17.0) 1.17.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.core:core-ktx](https://maven.google.com/web/index.html#androidx.core:core-ktx:1.17.0) 1.17.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.core:core-viewtree](https://maven.google.com/web/index.html#androidx.core:core-viewtree:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.customview:customview-poolingcontainer](https://maven.google.com/web/index.html#androidx.customview:customview-poolingcontainer:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.documentfile:documentfile](https://maven.google.com/web/index.html#androidx.documentfile:documentfile:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.dynamicanimation:dynamicanimation](https://maven.google.com/web/index.html#androidx.dynamicanimation:dynamicanimation:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.emoji2:emoji2](https://maven.google.com/web/index.html#androidx.emoji2:emoji2:1.4.0) 1.4.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.graphics:graphics-path](https://maven.google.com/web/index.html#androidx.graphics:graphics-path:1.0.1) 1.0.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.interpolator:interpolator](https://maven.google.com/web/index.html#androidx.interpolator:interpolator:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.legacy:legacy-support-core-utils](https://maven.google.com/web/index.html#androidx.legacy:legacy-support-core-utils:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-common](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-common:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-common-java8](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-common-java8:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-common-jvm](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-common-jvm:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-livedata](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-livedata:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-livedata-core](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-livedata-core:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-livedata-core-ktx](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-livedata-core-ktx:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-process](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-process:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime-android](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime-android:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime-compose](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime-compose:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime-compose-android](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime-compose-android:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime-ktx](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime-ktx:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-runtime-ktx-android](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-runtime-ktx-android:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-service](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-service:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-viewmodel](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-viewmodel:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-viewmodel-android](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-viewmodel-android:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-viewmodel-ktx](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-viewmodel-ktx:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-viewmodel-savedstate](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-viewmodel-savedstate:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.lifecycle:lifecycle-viewmodel-savedstate-android](https://maven.google.com/web/index.html#androidx.lifecycle:lifecycle-viewmodel-savedstate-android:2.9.4) 2.9.4 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.loader:loader](https://maven.google.com/web/index.html#androidx.loader:loader:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.localbroadcastmanager:localbroadcastmanager](https://maven.google.com/web/index.html#androidx.localbroadcastmanager:localbroadcastmanager:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.print:print](https://maven.google.com/web/index.html#androidx.print:print:1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.profileinstaller:profileinstaller](https://maven.google.com/web/index.html#androidx.profileinstaller:profileinstaller:1.4.0) 1.4.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.room:room-common](https://maven.google.com/web/index.html#androidx.room:room-common:2.7.0) 2.7.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.room:room-common-jvm](https://maven.google.com/web/index.html#androidx.room:room-common-jvm:2.7.0) 2.7.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.room:room-runtime](https://maven.google.com/web/index.html#androidx.room:room-runtime:2.7.0) 2.7.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.room:room-runtime-android](https://maven.google.com/web/index.html#androidx.room:room-runtime-android:2.7.0) 2.7.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.savedstate:savedstate](https://maven.google.com/web/index.html#androidx.savedstate:savedstate:1.3.2) 1.3.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.savedstate:savedstate-android](https://maven.google.com/web/index.html#androidx.savedstate:savedstate-android:1.3.2) 1.3.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.savedstate:savedstate-compose](https://maven.google.com/web/index.html#androidx.savedstate:savedstate-compose:1.3.2) 1.3.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.savedstate:savedstate-compose-android](https://maven.google.com/web/index.html#androidx.savedstate:savedstate-compose-android:1.3.2) 1.3.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.savedstate:savedstate-ktx](https://maven.google.com/web/index.html#androidx.savedstate:savedstate-ktx:1.3.2) 1.3.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.sqlite:sqlite](https://maven.google.com/web/index.html#androidx.sqlite:sqlite:2.5.0) 2.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.sqlite:sqlite-android](https://maven.google.com/web/index.html#androidx.sqlite:sqlite-android:2.5.0) 2.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.sqlite:sqlite-framework](https://maven.google.com/web/index.html#androidx.sqlite:sqlite-framework:2.5.0) 2.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.sqlite:sqlite-framework-android](https://maven.google.com/web/index.html#androidx.sqlite:sqlite-framework-android:2.5.0) 2.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.startup:startup-runtime](https://maven.google.com/web/index.html#androidx.startup:startup-runtime:1.1.1) 1.1.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.tracing:tracing](https://maven.google.com/web/index.html#androidx.tracing:tracing:1.2.0) 1.2.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.tracing:tracing-ktx](https://maven.google.com/web/index.html#androidx.tracing:tracing-ktx:1.2.0) 1.2.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.transition:transition](https://maven.google.com/web/index.html#androidx.transition:transition:1.6.0) 1.6.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.versionedparcelable:versionedparcelable](https://maven.google.com/web/index.html#androidx.versionedparcelable:versionedparcelable:1.1.1) 1.1.1 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.window:window](https://maven.google.com/web/index.html#androidx.window:window:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.window:window-core](https://maven.google.com/web/index.html#androidx.window:window-core:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.window:window-core-android](https://maven.google.com/web/index.html#androidx.window:window-core-android:1.5.0) 1.5.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.work:work-runtime](https://maven.google.com/web/index.html#androidx.work:work-runtime:2.11.0) 2.11.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [androidx.work:work-runtime-ktx](https://maven.google.com/web/index.html#androidx.work:work-runtime-ktx:2.11.0) 2.11.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [com.google.guava:listenablefuture](https://central.sonatype.com/artifact/com.google.guava/listenablefuture/1.0) 1.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [com.squareup.okhttp3:okhttp](https://central.sonatype.com/artifact/com.squareup.okhttp3/okhttp/4.12.0) 4.12.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [com.squareup.okio:okio](https://central.sonatype.com/artifact/com.squareup.okio/okio/3.6.0) 3.6.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [com.squareup.okio:okio-jvm](https://central.sonatype.com/artifact/com.squareup.okio/okio-jvm/3.6.0) 3.6.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [net.java.dev.jna:jna](https://central.sonatype.com/artifact/net.java.dev.jna/jna/5.18.1) 5.18.1 | LGPL-2.1-or-later OR Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlin:kotlin-stdlib](https://central.sonatype.com/artifact/org.jetbrains.kotlin/kotlin-stdlib/2.2.10) 2.2.10 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlin:kotlin-stdlib-common](https://central.sonatype.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-common/2.2.10) 2.2.10 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlin:kotlin-stdlib-jdk7](https://central.sonatype.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk7/1.9.10) 1.9.10 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlin:kotlin-stdlib-jdk8](https://central.sonatype.com/artifact/org.jetbrains.kotlin/kotlin-stdlib-jdk8/1.9.10) 1.9.10 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-android](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-android/1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-core](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-core/1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlinx:kotlinx-coroutines-core-jvm](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-coroutines-core-jvm/1.10.2) 1.10.2 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlinx:kotlinx-serialization-core](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-serialization-core/1.7.3) 1.7.3 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains.kotlinx:kotlinx-serialization-core-jvm](https://central.sonatype.com/artifact/org.jetbrains.kotlinx/kotlinx-serialization-core-jvm/1.7.3) 1.7.3 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jetbrains:annotations](https://central.sonatype.com/artifact/org.jetbrains/annotations/23.0.0) 23.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |
| [org.jspecify:jspecify](https://central.sonatype.com/artifact/org.jspecify/jspecify/1.0.0) 1.0.0 | Apache-2.0 |  | Android | [8](OPEN-SOURCE-LICENCES.txt#L467) |

</details>

<details><summary><strong>Everything else (27)</strong></summary>

| Part and source | Licence | Copyright | In ezDNS for | Text |
|---|---|---|---|---|
| [addr2line (inside Rust std)](https://crates.io/crates/addr2line/0.25.1) 0.25.1 | MIT OR Apache-2.0 |  | All | [1](OPEN-SOURCE-LICENCES.txt#L5) |
| [Airport/PoP city table (pops.json)](https://ourairports.com/data/)  | public domain (claimed: OurAirports) |  | All |  |
| [Android NDK runtime code (compiler-rt, libunwind)](https://llvm.org/LICENSE.txt) NDK 29.0.14206865 | Apache-2.0 WITH LLVM-exception |  | Android | [6](OPEN-SOURCE-LICENCES.txt#L157) |
| [AWS-LC](https://github.com/aws/aws-lc) 5.7.0 | ISC AND (Apache-2.0 OR ISC) AND Apache-2.0 AND MIT AND BSD-3-Clause AND (Apache-2.0 OR ISC OR MIT) AND (Apache-2.0 OR ISC OR MIT-0) |  | All | [16](OPEN-SOURCE-LICENCES.txt#L866) [17](OPEN-SOURCE-LICENCES.txt#L1188) |
| [BoringSSL and fiat-crypto code in ring](https://github.com/briansmith/ring) ring 0.17.14 | Apache-2.0 AND ISC; fiat: MIT option |  | All | [27](OPEN-SOURCE-LICENCES.txt#L1668) [28](OPEN-SOURCE-LICENCES.txt#L1683) [29](OPEN-SOURCE-LICENCES.txt#L1960) [30](OPEN-SOURCE-LICENCES.txt#L1979) |
| Country names (countries.json)  | Not known yet |  | All |  |
| [gimli (inside Rust std)](https://crates.io/crates/gimli/0.32.3) 0.32.3 | MIT OR Apache-2.0 |  | All | [75](OPEN-SOURCE-LICENCES.txt#L3856) |
| [glibc start-up objects](https://sourceware.org/glibc/) Fedora 43 / Debian 12 | LGPL-2.1-or-later with linking exception |  | Linux |  |
| [Google search domain list (google-domains.txt)](https://www.google.com/supported_domains)  | Not known yet |  | All |  |
| [hashbrown (inside Rust std)](https://crates.io/crates/hashbrown/0.16.1) 0.16.1 | MIT OR Apache-2.0 |  | All | [78](OPEN-SOURCE-LICENCES.txt#L3949) |
| [IANA time zone locations (atlas.json 'zones')](https://data.iana.org/time-zones/tzdb/zone.tab)  | public domain (claimed) |  | All |  |
| [libffi (inside JNA libjnidispatch.so)](https://github.com/java-native-access/jna/tree/5.18.1/native/libffi) as bundled in JNA 5.18.1 | MIT | Copyright (c) Anthony Green, Red Hat, Inc and others (see text) | Android | [107](OPEN-SOURCE-LICENCES.txt#L4783) |
| [libgcc (static libgcc\_eh / libgcc)](https://gcc.gnu.org/) Fedora gcc 15.3.1 (Linux x86\_64), Debian gcc 12.2.0 (Linux arm64/armv7), mingw64-gcc 15.2.1 (Windows x86\_64) | GPL-3.0-or-later WITH GCC-exception-3.1 |  | Windows, Linux |  |
| [llvm-mingw runtime (libunwind, compiler-rt)](https://github.com/mstorsjo/llvm-mingw/releases/tag/20261215) 20261215 | Apache-2.0 WITH LLVM-exception |  | Windows | [6](OPEN-SOURCE-LICENCES.txt#L157) |
| [LZMA decompressor (NSIS)](https://github.com/kichik/nsis/tree/v311) NSIS 3.11 | CPL-1.0 with NSIS special exception | Igor Pavlov, Amir Szekely (see NSIS COPYING) | Windows | [113](OPEN-SOURCE-LICENCES.txt#L4941) |
| Map land grid (atlas.json 'land', 76x30)  | Not known yet |  | All |  |
| [Material Symbols: escalator\_warning](https://github.com/google/material-design-icons/tree/master/symbols/android/escalator_warning)  | Apache-2.0 | Copyright Google LLC | Android | [117](OPEN-SOURCE-LICENCES.txt#L5171) |
| [memchr (inside Rust std)](https://crates.io/crates/memchr/2.7.6) 2.7.6 | Unlicense OR MIT |  | Windows | [5](OPEN-SOURCE-LICENCES.txt#L130) |
| [MinGW-w64 runtime (CRT)](https://github.com/mingw-w64/mingw-w64/tree/v13.0.0)  | ZPL-2.1 AND other permissive parts (see text) |  | Windows | [120](OPEN-SOURCE-LICENCES.txt#L5433) |
| [miniz\_oxide (inside Rust std)](https://crates.io/crates/miniz_oxide/0.8.9) 0.8.9 | MIT OR Zlib OR Apache-2.0 |  | Android, Linux | [121](OPEN-SOURCE-LICENCES.txt#L5679) |
| [NSIS (installer stub, System.dll, nsExec.dll, script headers)](https://github.com/kichik/nsis/tree/v311) 3.11 | Zlib | Copyright (C) 1999-2025 Contributors (see COPYING) | Windows | [113](OPEN-SOURCE-LICENCES.txt#L4941) |
| [object (inside Rust std)](https://crates.io/crates/object/0.37.3) 0.37.3 | MIT OR Apache-2.0 |  | Mac, Windows | [126](OPEN-SOURCE-LICENCES.txt#L5812) |
| [Public Suffix List (inside OkHttp)](https://publicsuffix.org/list/public_suffix_list.dat)  | MPL-2.0 |  | Android | [135](OPEN-SOURCE-LICENCES.txt#L6422) [136](OPEN-SOURCE-LICENCES.txt#L6433) |
| [Rust standard library](https://github.com/rust-lang/rust/tree/1.96.0) 1.96.0 | MIT OR Apache-2.0 | Copyright (c) The Rust Project Contributors | All | [147](OPEN-SOURCE-LICENCES.txt#L7052) [148](OPEN-SOURCE-LICENCES.txt#L7083) |
| [rustc-demangle (inside Rust std)](https://crates.io/crates/rustc-demangle/0.1.27) 0.1.27 | MIT OR Apache-2.0 |  | All | [33](OPEN-SOURCE-LICENCES.txt#L2058) |
| [SQLite](https://sqlite.org/copyright.html) 3.54.1 | Public domain | public domain | All |  |
| [WebView2Loader.dll (Microsoft WebView2 SDK)](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.3800.47) 1.0.3800.47 | BSD-3-Clause | Copyright (C) Microsoft Corporation. All rights reserved. | Windows | [197](OPEN-SOURCE-LICENCES.txt#L8802) |

</details>

Some parts use the Mozilla Public License 2.0. You can get their source code through the link on their name. JNA offers two licences, and we use it under Apache-2.0.

## Not inside, but we couldn't do without them

- **Blocklists:** AdGuard, HaGeZi, OISD, UT1, Steven Black and ShadowWhisperer keep the lists of junk mail. ezDNS downloads a list only when it's switched on, straight from its makers and under their terms.
- **DNS services:** Quad9, Cloudflare, Google, AdGuard, Mullvad, DNS4EU, Control D and CleanBrowsing are the post offices.
- **Your own system:** on Linux, ezDNS uses the GTK and WebKitGTK that are already on your computer. On Windows, it uses Microsoft Edge WebView2.

## Where we still owe you something

**The texts belong inside the app.** The 0.5.4 downloads don't carry them yet, and that was our mistake. This page makes up for it now, and the next version will bring the full list along, at the bottom of About.

**Five small pieces of data are still being traced.** We won't name a source we can't prove.

- The dotted world map: where the shape of the land came from.
- The country names: which list they were based on.
- Google's search addresses: from Google's public list, but we found no licence for it.
- City locations: our notes say OurAirports, which is public domain. We haven't compared them yet.
- Time zone points: our notes say the IANA time zone database, also public domain and not compared yet.

Did we forget someone, or get something wrong? [Tell us](https://github.com/NamasteJasutin/ezdns-app/issues) and we'll fix it. ezDNS itself is [free to use, but not open source](LICENSE.md).
