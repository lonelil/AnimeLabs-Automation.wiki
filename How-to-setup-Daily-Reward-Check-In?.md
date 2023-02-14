## 1. Fork the repo
Fork https://github.com/lonelil/AnimeLabs-Automation

<img width="501" alt="image" src="https://user-images.githubusercontent.com/51315646/218881952-eb31ef48-acaf-4001-b256-a8db894af59b.png">

## 2. Visit the certain anime game’s social platform.

Open inspect element and paste the following code in the console tab.

```js
let cookies = Object.fromEntries(document.cookie.split('; ').map(v=>v.split(/=(.*)/s).map(decodeURIComponent)))
alert(`Please copy the value below and follow the guide.\n\n{ "ltuid": "${cookies.ltuid}", "ltoken": "${cookies.ltoken}" }`)
```

Copy the string that it provides.

<img width="356" alt="image" src="https://user-images.githubusercontent.com/51315646/218882553-23865417-7d41-4ba8-99c1-cf58ecaed5f6.png">

## 3. Input values

Return to the fork you have created on github and press on the settings tab.

<img width="882" alt="image" src="https://user-images.githubusercontent.com/51315646/218882747-911fba6d-e3cd-4121-857b-d076935e82e8.png">

Next, press on this option.

<img width="336" alt="image" src="https://user-images.githubusercontent.com/51315646/218882948-05b9846b-3640-4568-8506-14cdd8b2b2dd.png">

Now, click on the "New repository secret" button.

<img width="823" alt="image" src="https://user-images.githubusercontent.com/51315646/218882990-1f1575ff-869b-4cdc-bd10-1cc60eb7cbce.png">

Input these values.

<img width="877" alt="image" src="https://user-images.githubusercontent.com/51315646/218883262-feb05ebb-ef5a-4e6c-8412-8a2467e82dab.png">

For one account, input `[THE VALUE YOU GOT FROM THE POPUP]`

Example: `[{ "ltuid": "XXXXXXXXXXXXX", "ltoken": "XXXXXXXXXXXXX" }]`

For multiple account, input `[THE VALUE YOU GOT FROM THE POPUP, THE SECOND VALUE YOU GOT FROM THE POPUP]`

Example: [{ "ltuid": "XXXXXXXXXXXXX", "ltoken": "XXXXXXXXXXXXX" }, { "ltuid": "XXXXXXXXXXXXX", "ltoken": "XXXXXXXXXXXXX" }]

Now, press "Add Secret"

## (Optional) Discord Webhook Notifications

<img width="501" alt="image" src="https://user-images.githubusercontent.com/51315646/218883884-8519c777-63f9-4561-8200-d40f9ad8b735.png">

Firstly, create a Discord Webhook

<img width="704" alt="image" src="https://user-images.githubusercontent.com/51315646/218883996-4057fefe-a083-4305-9114-a942e81ef8d6.png">

Secondly, press Copy Webhook URL

<img width="709" alt="image" src="https://user-images.githubusercontent.com/51315646/218884100-7b8403d6-03b9-4a6d-9ffe-2fb65b7a524d.png">

Thirdly, click on "New repository secret"

<img width="823" alt="image" src="https://user-images.githubusercontent.com/51315646/218882990-1f1575ff-869b-4cdc-bd10-1cc60eb7cbce.png">

Now, fill in the options.

<img width="880" alt="image" src="https://user-images.githubusercontent.com/51315646/218884431-b224f0c2-e451-460c-a593-4c8a44756ca5.png">

Last, press "Add Secret"

Now, you would be notified every time the bot claims for you!

## 4. Start the Bot!

Firstly, goto the actions tab.

<img width="875" alt="image" src="https://user-images.githubusercontent.com/51315646/218884645-4288234a-a5d8-4057-80a4-50e51c49048d.png">

Secondly, press on the green button.

<img width="843" alt="image" src="https://user-images.githubusercontent.com/51315646/218884702-a70a3cc5-34b6-47dd-8bf2-0aa14f302bec.png">

Thirdly, Press "Daily Reward Check In" on the side.

<img width="323" alt="image" src="https://user-images.githubusercontent.com/51315646/218884927-a4038d1a-7ca2-48fd-b4af-87ff3b79caca.png">

Now, press on enable workflows.

<img width="1086" alt="image" src="https://user-images.githubusercontent.com/51315646/218884980-eb73e81f-7512-4c57-838d-48cb5eb66f60.png">

The script will now auto run every 24 hours without you having to do anything!