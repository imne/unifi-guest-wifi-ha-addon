# Unifi Guest Wi-Fi Voucher Generator

Generate guest WiFi tokens (UniFi hotspot vouchers) from the Home Assistant sidebar.

## Setup

1. In UniFi Network: Settings → Control Plane → Integrations → **Create API Key**.
2. On the add-on's **Configuration** tab, fill in:
   - **Router address**: your UniFi console, for example `192.168.1.1`
   - **API key**: the key from step 1
   - **Verify the router's certificate**: leave off for a console with its built-in
     self-signed certificate
3. Save, start (or restart) the add-on, and open **Guest WiFi** in the sidebar.

### Or set it up in the app

Leave the router address and API key empty on the Configuration tab. The app then asks for
them the first time you open it, checks them against the router, and remembers them. Change
them later with **Router settings** at the top of the page.

Values on the Configuration tab always win; while they are set, the app has no
"Router settings" link.

## Use it in automations

Import the script blueprint (Settings → Automations & scenes → Blueprints → Import
blueprint):

    https://github.com/imne/unifi-guest-wifi-ha-addon/blob/main/blueprints/script/guest_wifi_generate_token.yaml

Create a script from it, for example `script.guest_wifi_generate_token`. Calling the script
creates the tokens and hands them back to the automation:

```yaml
actions:
  - action: script.guest_wifi_generate_token
    data:
      count: 1                # optional, default 1
      lifetime_minutes: 1440  # optional, default from the script
      devices: 1              # optional, devices per token
      note: Front door        # optional
    response_variable: wifi
  - action: notify.mobile_app_my_phone
    data:
      message: >-
        {% if wifi.code %}Guest WiFi code: {{ wifi.code }}
        {% else %}Could not make a WiFi code: {{ wifi.error }}{% endif %}
```

`wifi.code` is the first token, `wifi.codes` all of them, and `wifi.error` says what went
wrong (then `wifi.code` is empty).

Under the hood, for your own scripts: the add-on listens for the event
`guest_wifi_generate` (data: `count`, `lifetime_minutes`, `devices`, `note`, `request_id`),
then updates `sensor.guest_wifi_last_token` (state: the newest code; attributes: `codes`,
`request_id`, `error`, ...), keeps `sensor.guest_wifi_tokens` current (state: number of
unused tokens; attribute `tokens`: the newest ten with `status` unused / in_use / expired)
and fires `guest_wifi_tokens_generated` or
`guest_wifi_generate_failed`. As a safety net, automations can create at most 60 tokens
per hour.

## Dashboard card

The add-on installs a **Guest WiFi** card: it makes a new token with one tap and shows it
large, with a Copy button, for 15 minutes. After that the token moves to the history,
where it can still be copied. Below that it can list a **history** of the newest
tokens, each marked **Unused**, **In use** (with the time it ends) or **Expired**. The
**History** switch at the top of the card turns the list on or off; each browser
remembers its own choice. The list refreshes about once a minute.

1. Start the add-on. Its log says "dashboard card installed". If the log also asks for it,
   restart Home Assistant once (needed the first time Home Assistant gets a `www` folder).
2. Edit a dashboard → Add card → search for **Guest WiFi** (reload the browser page if it
   is not listed).

Card settings: title, default lifetime, devices per token, note, whether the history
starts switched on (`show_history`), how many tokens it lists (`history_count`, up to 10),
how long a new token stays on the main view (`recent_minutes`, 15 by default),
and **script** (only needed if you want the card to use your own script).

The card is copied to `www/guest-wifi-manager/` in your Home Assistant configuration and
registered under Settings → Dashboards → ⋮ → Resources. Turn off "Install the dashboard
card" on the Configuration tab if you don't want that. With dashboards in YAML mode, add
the resource yourself: `/local/guest-wifi-manager/guest-wifi-card.js`, type `module`.

## Who can use it

Every Home Assistant user can open **Guest WiFi** in the sidebar and use the dashboard
card: generate tokens, see recent ones and revoke them. Only administrators can connect
or change the router.

- The dashboard card generates through `script.guest_wifi_generate_token`, which the add-on
  creates if it does not exist. Turn off **Create the token script** on the Configuration
  tab if you do not want that; then only administrators can generate from the card, unless
  you set your own script in the card's settings.
- Turn on **Administrators only** on the Configuration tab to limit the add-on to
  administrators. Other users then get a short notice instead of the page, and the card
  and the script refuse their requests.

## Good to know

- A token's lifetime counts from the guest's first login, not from when it is generated.
- Token codes appear in the two sensors above, so anyone who can see entities in your Home
  Assistant can read them.
- Only tokens made by this app (note starting with `guest-wifi`) are listed or can be revoked.
- Home Assistant must be able to reach the UniFi console on port 443.
- The address and API key stay on your Home Assistant machine (the add-on's
  configuration, or its private data folder when entered in the app); the key is never
  shown in the app.
- "Verify the router's certificate" should stay off for a console with its built-in
  self-signed certificate.
