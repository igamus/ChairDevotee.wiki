# What can I do on ShareVIP?

On ShareVIP, you can peruse a variety of listings (spots) and see what people think of them, by perusing average ratings and user-posted reviews. You can think of the functionality showcased on ShareVIP in terms of technical features.

1. User accounts
2. Spots (full CRUD feature)
3. Reviews (CRD feature)

## 1. User accounts

ShareVIP uses JWT tokens as cookies and verifies user passwords saved in hashes, allowing for users to register and securely sign into accounts on ShareVIP. Users without an account can see spot listings, but users with accounts gain access to more features on the site, gaining the ability to create, delete, and edit spots and reviews.

## 2. Spots

ShareVIP provides users with full CRUD interactivity with Spots, allowing them to

* Create spots (logged-in users only)
* Read/see spots
* Update their spots (logged-in users on their own spots only)
* Delete their spots (logged-in users on their own spots only)

## 3. Reviews

ShareVIP provides users with the ability to

* Create reviews of other user's spots (logged-in users only)
* Read reviews on user spots
* Delete their own reviews (logged-in users on their own spots only)