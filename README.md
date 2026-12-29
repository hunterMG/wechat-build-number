# WeChat build numbers

This page distinguishes between WeChat for macOS distributed via the [official website](https://weixin.qq.com/) and the Mac App Store (MAS) release history.

This is a repository for users to query the correspondence between WeChat's internal build numbers and public version numbers. The information in this repository is not yet complete. If you know the internal build number of a particular version, please submit an issue.

If you have a specific version of WeChat installed, you can find the internal build number in `/Applications/WeChat.app/Contents/Info.plist` under the key `CFBundleVersion`. The public version number is under the key `CFBundleShortVersionString`.

## Official website versions

These versions come from the [Homebrew Cask `wechat.rb` commit history](https://github.com/Homebrew/homebrew-cask/commits/main/Casks/w/wechat.rb), which tracks the direct-download packages on WeChat’s official CDN. The cask stores values as `public-version,internal-build`. An em dash means that the historical cask entry did not include an internal build number.

| Official website public version | Internal build number |
| --- | ---: |
| 4.2.2.13 | 270861 |
| 4.2.1.100 | 270692 |
| 4.2.1.99 | 270691 |
| 4.2.1.98 | 270690 |
| 4.2.1.96 | 270688 |
| 4.2.1.12 | 270604 |
| 4.2.1.9 | 270601 |
| 4.2.0.54 | 270390 |
| 4.2.0.17 | 270353 |
| 4.2.0.16 | 270352 |
| 4.2.0.15 | 270351 |
| 4.2.0.12 | 270348 |
| 4.1.15.55 | 270135 |
| 4.1.15.54 | 270134 |
| 4.1.15.53 | 270133 |
| 4.1.15.22 | 270102 |
| 4.1.15.20 | 270100 |
| 4.1.15.19 | 270099 |
| 4.1.15.18 | 270098 |
| 4.1.15.17 | 270097 |
| 4.1.15.15 | 270095 |
| 4.1.15.14 | 270094 |
| 4.1.15.13 | 270093 |
| 4.1.13.63 | 269631 |
| 4.1.13.62 | 269630 |
| 4.1.13.61 | 269629 |
| 4.1.13.60 | 269628 |
| 4.1.13.59 | 269627 |
| 4.1.13.11 | 269579 |
| 4.1.13.10 | 269578 |
| 4.1.13.8 | 269576 |
| 4.1.13.7 | 269575 |
| 4.1.12.53 | 269365 |
| 4.1.12.29 | 269341 |
| 4.1.12.28 | 269340 |
| 4.1.12.27 | 269339 |
| 4.1.12.25 | 269337 |
| 4.1.11.55 | 41755 |
| 4.1.11.54 | 41754 |
| 4.1.11.53 | 41748 |
| 4.1.11.52 | 41747 |
| 4.1.11.51 | 41725 |
| 4.1.11.23 | 40493 |
| 4.1.11.21 | 40446 |
| 4.1.10.53 | 39917 |
| 4.1.10.31 | 39618 |
| 4.1.10.26 | 39601 |
| 4.1.10.24 | 39588 |
| 4.1.9.58 | 38959 |
| 4.1.9.57 | 38937 |
| 4.1.9.31 | 38495 |
| 4.1.9.27 | 38157 |
| 4.1.9.26 | 38109 |
| 4.1.8.106 | 37335 |
| 4.1.8.100 | 37261 |
| 4.1.8.67 | 36677 |
| 4.1.8.29 | 36603 |
| 4.1.8.28 | 36571 |
| 4.1.8.27 | 36559 |
| 4.1.7.57 | 34888 |
| 4.1.7.33 | 34377 |
| 4.1.7.31 | 34367 |
| 4.1.7.30 | 34346 |
| 4.1.6.47 | 33480 |
| 4.1.6.12 | 33055 |
| 4.1.6.11 | 33044 |
| 4.1.5.28 | 32288 |
| 4.1.5.26 | 32281 |
| 4.1.5.25 | 32270 |
| 4.1.5.17 | 31953 |
| 4.1.5.15 | 31927 |
| 4.1.4.17 | 31268 |
| 4.1.4.16 | 31264 |
| 4.1.2.17 | 30527 |
| 4.1.2.16 | 30516 |
| 4.1.0.34 | 29721 |
| 4.1.0.32 | 29672 |
| 4.1.0.29 | 29671 |
| 4.1.0.21 | 29670 |
| 4.1.0.19 | 29668 |
| 4.1.0.18 | 29667 |
| 4.1.0.15 | 29661 |
| 4.0.6.25 | 29387 |
| 4.0.6.19 | 29383 |
| 4.0.6.18 | 29382 |
| 4.0.6.17 | 29381 |
| 4.0.6.16 | 29381 |
| 4.0.6.13 | 29379 |
| 4.0.5.27 | 29258 |
| 4.0.5.25 | 29257 |
| 4.0.3.93 | 29123 |
| 4.0.3 | — |
| 3.8.10.17 | 28632 |
| 3.8.9.17 | — |
| 3.8.8.19 | — |
| 3.8.8.18 | — |
| 3.8.8.17 | — |
| 3.8.7.18 | — |
| 3.8.7.17 | — |
| 3.8.6.18 | — |
| 3.8.6.17 | — |
| 3.8.5.18 | — |
| 3.8.5.17 | — |
| 3.8.4.20 | — |
| 3.8.4.19 | — |
| 3.8.4.18 | — |
| 3.8.2.21 | — |
| 3.8.2.20 | — |
| 3.8.2.19 | — |

## Mac App Store versions

These public versions come from the [WeChat Mac App Store version history](https://apps.apple.com/us/app/wechat/id836500024?mt=12). Apple’s listing does not publish the MAS package’s internal build number.

| MAS public version | Internal build number |
| --- | ---: |
| 4.2.1 | — |
| 4.2.0 | — |
| 4.1.15 | — |
| 4.1.13 | — |
| 4.1.11 | — |
| 4.1.10 | — |
| 4.1.9 | — |
| 4.1.8 | — |
| 4.1.7 | — |
| 4.1.5 | — |
| 4.1.4 | — |
| 4.1.2 | — |
| 4.1.1 | — |
| 4.1.0 | — |
| 4.0.6 | — |
| 4.0.5 | — |
| 3.8.10 | — |
| 3.8.9 | — |
| 3.8.8 | — |
| 3.8.7 | — |
| 3.8.6 | — |
| 3.8.5 | — |
| 3.8.4 | — |
| 3.8.3 | — |
| 3.8.2 | — |
| 3.8.1 | — |
| 3.8.0 | — |
