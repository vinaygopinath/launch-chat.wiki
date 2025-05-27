# Problem
Launch Chat is limited to opening chats with WhatsApp, Signal and Telegram.

# Context
* The list of apps with which a phone number or username can be opened with is hardcoded into the app
* Some users have requested support for less commonly used apps like [WhatsApp Business](https://github.com/vinaygopinath/launch-chat/issues/52), [Viber](https://github.com/vinaygopinath/launch-chat/issues/40), [SimpleX](https://github.com/vinaygopinath/launch-chat/issues/37) and [Threema](https://github.com/vinaygopinath/launch-chat/issues/38). Also see the [feature request](https://github.com/vinaygopinath/launch-chat/issues/41) associated with this document.

## Technical context
* For each app supported by Launch Chat at the moment, the app is aware of a URL (or Android intent) which can be invoked with a given phone number or username. See [IntentHelper](https://github.com/vinaygopinath/launch-chat/blob/7a6ea449e7f88a4c2a33df0c5ffedcf7e9465c86/app/src/main/kotlin/org/vinaygopinath/launchchat/helpers/IntentHelper.kt#L40-L58) as of 1.4.1.

# Solution
Allow users to customize the list of supported apps and "Open with" actions.

## Overview
* Maintain a list of predefined messenger apps known to Launch Chat
* Allow users to enable/disable predefined messenger app "Open with" buttons
* Add option to add a custom messenger app

# Technical requirements

## What does Launch Chat need to know about a messenger app?
To launch a conversation with a messenger app, Launch Chat needs to know

### General information
| Property | Description | Example |
| :---:    | :---       | :---: |
| App name (required) | The name of the messenger app | Signal |
| App icon file (optional) | The image file on your device that represents the messenger app icon | (Download the icon onto your device and select it) |
| Does the app support conversations with phone numbers, usernames, or both? (required) | Some messenger apps exclusively use phone numbers (WhatsApp), usernames, or both (Signal). Choose what this messenger app supports. If you're not sure, consult the messenger app developer documentation or [start a discussion](https://github.com/vinaygopinath/launch-chat/discussions/new?category=q-a) | Username-only, phone number-only, both |

### Launch information
| Property | Description | Example |
| :---:    | :---       | :---: |
| Does the app support launching by intent or URL, or both? (required) | Android apps can communicate with one another through intents. Based on the messenger app developer documentation, does the app support launching by intent or URL, or both? Note that the messenger app **must** support launching by intent or URL for it to be registered as a custom messenger app with Launch Chat | Intent-only, URL-only, both |

### If the app supports conversations with a phone number
| Property | Description | Example |
| :---:    | :---       | :---: |
| Phone number Android launch intent (optional) | The dedicated Android intent to launch a conversation with a phone number, if any, including placeholder(s) for the phone number and message | `whatsapp://send/?phone=[phone-number]&text=[message]`<br/><br/>Reference: https://faq.whatsapp.com/511210730860677/?cms_platform=android |
| Phone number launch URL (optional) | The dedicated URL to launch a conversation with a phone number, if any, including placeholder(s) for the phone number and message | `https://wa.me/[phone-number]?text=[message]`<br/><br/>Reference: https://faq.whatsapp.com/5913398998672934 |

### If the app supports conversations with a username
| Property | Description | Example |
| :---:    | :---       | :---: |
| Username Android launch intent (optional) | The dedicated Android intent to launch a conversation with a username, if any, including placeholder(s) for the phone number and message | `https://signal.me/#eu/[phone-number]`<br/></br/>Reference: https://signal.miraheze.org/wiki/Signal.me_URLs |
| Username launch URL (optional) | The dedicated URL to launch a conversation with a username, if any, including placeholder(s) for the phone number and message | (Not available) |

## Predefined messenger app list

### WhatsApp
| Property | Value |
| :---:    | :---: |
| App name | WhatsApp |
| App icon file (optional) | [Already in project repo](https://github.com/vinaygopinath/launch-chat/blob/7a6ea449e7f88a4c2a33df0c5ffedcf7e9465c86/app/src/main/res/drawable/ic_whatsapp.xml) |
| Does the app support conversations with phone numbers, usernames, or both? | Phone number only |
| Does the app support launching by intent or URL, or both? | Both |
| Phone number Android launch intent | `whatsapp://send/?phone=[phone-number]&text=[message]` ([Reference](https://faq.whatsapp.com/511210730860677/?cms_platform=android)) Requires package name selection: `com.whatsapp` |
| Phone number launch URL | `https://wa.me/[phone-number]?text=[message]` ([Reference](https://faq.whatsapp.com/5913398998672934)), package selection recommended to avoid WhatsApp and WhatsApp Business contention and to avoid browser roundtrip even if only one is installed |
| Username Android launch intent | N/A |
| Username launch URL | N/A |


### WhatsApp Business 
| Property | Value |
| :---:    | :---: |
| App name | WhatsApp Business |
| App icon file (optional) | TODO |
| Does the app support conversations with phone numbers, usernames, or both? | Phone number only |
| Does the app support launching by intent or URL, or both? | Both |
| Phone number Android launch intent | `whatsapp://send/?phone=[phone-number]&text=[message]` ([Reference](https://faq.whatsapp.com/511210730860677/?cms_platform=android)) Requires package name selection: `com.whatsapp.w4b` |
| Phone number launch URL | `https://wa.me/[phone-number]?text=[message]` ([Reference](https://faq.whatsapp.com/5913398998672934)), package selection recommended to avoid WhatsApp and WhatsApp Business contention and to avoid browser roundtrip even if only one is installed |
| Username Android launch intent | N/A |
| Username launch URL | N/A |

### Signal
| Property | Value |
| :---:    | :---: |
| App name | Signal |
| App icon file (optional) | [Already in project repo](https://github.com/vinaygopinath/launch-chat/blob/7a6ea449e7f88a4c2a33df0c5ffedcf7e9465c86/app/src/main/res/drawable/ic_signal.xml) |
| Does the app support conversations with phone numbers, usernames, or both? | Both |
| Does the app support launching by intent or URL, or both? | URL only |
| Phone number Android launch intent | N/A |
| Phone number launch URL | https://signal.me/#p/[phone-number] ([Reference](https://signal.miraheze.org/wiki/Signal.me_URLs)) |
| Username Android launch intent | N/A |
| Username launch URL | https://signal.me/#eu/[username] ([Reference](https://signal.miraheze.org/wiki/Signal.me_URLs)) |

### SMS
| Property | Value |
| :---:    | :---: |
| App name | SMS |
| App icon file (optional) | To be decided |
| Does the app support conversations with phone numbers, usernames, or both? | Phone numbers |
| Does the app support launching by intent or URL, or both? | Intent only |
| Phone number Android launch intent | smsto:[phone-number]?body=[message] ([Reference](https://developer.android.com/guide/components/intents-common#SendMessage)) |
| Phone number launch URL | N/A |
| Username Android launch intent | N/A |
| Username launch URL | N/A |




