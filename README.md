# Pizza buddy quiz

A party icebreaker for Pizzas & Pyjamas. Guests scan a QR code, answer a two-minute quiz and get matched with a pizza buddy for the night. It is a friendship match, not a dating one.

- Guests need no account. Answers are encrypted on the guest's phone and sent through the free ntfy.sh relay, so only the host link can read them.
- The host link holds the private key in the part after `#`, which browsers never send to any server. It is not in this repo.
- Matching: 60% shared answers (starred answers count 5 times) and 40% similar personality from the Ten-Item Personality Inventory, paired most-compatible first.
