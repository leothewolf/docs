# Privacy Policy For Iko

Last updated: December 21, 2026

This document entails the privacy policy and agreement that you accept when adding Iko to a server, or as a member of such a server. This document does not supersede the [Discord Terms of Service](https://discord.com/terms) or the [Developer Terms of Service](https://discord.com/developers/docs/policies-and-agreements/developer-terms-of-service).

<br>

## Information Collection and Use

We try our best to minimize data collection to only what is strictly necessary for the bot to function. The data we collect is tied to your Discord account, server, channel, role, or message IDs and is used solely to operate Iko's features. If you delete your Discord account, the data tied to that account cannot be used to identify you.

<br>

We collect and store data when you use specific Iko features. Those features are described below.

<br>

> **Warning**
>
> All data listed below is only stored as a result of an explicit action taken by a server administrator or user. Iko does not use your data for advertising, does not sell it, and does not use it to train machine learning or AI models. Disabling a feature or removing Iko from a server deletes the data tied to that feature.

<br>

+ `Welcome and Leave Messages` : The following data is stored when an administrator configures these messages:
    + `Guild ID` and `Channel ID` : to know where to send the message
    + `Message, embed text, colour and image link` : the text the administrator configured
    + Member details such as name and avatar are read at the moment of a join or leave to build the message and are not stored.

<br>

+ `Auto Roles, Role Menus, Reaction Roles, Role Pings and Join Pings` : `Guild ID`, `Channel ID`, `Role ID` and `Message ID` are stored so the bot knows which role to give or which channel to notify. No member profile data is stored.

<br>

+ `Verification` : The following data is stored while a member is completing verification:
    + `Guild ID` and `User ID` : to know who is verifying and for which server
    + `Captcha code`, `number of attempts` and `time` : to check the answer and limit retries
    + The entry for a member is deleted as soon as they finish verification. A server also keeps a count of how many members were verified, which is not tied to any person.

<br>

+ `Tickets` : The following data is stored while a ticket is open:
    + `User ID`, `Channel ID`, `Guild ID`, `Message ID` and `time` : to know which ticket belongs to which member
    + This entry is deleted when the ticket is closed or when the member leaves the server.

<br>

+ `Ticket Transcripts (optional)` : A server administrator can turn on transcripts for a ticket panel. When it is on:
    + Members are told in the ticket channel when it opens that the channel is being recorded and that they can close the ticket if they do not agree.
    + When the ticket is closed, the messages in that ticket channel (text, embeds and attachments) are put into a single HTML file and uploaded to a private channel in a private Discord server run by Iko's developers. Only the developers have access to it. The file stays on Discord and is not copied to any other storage.
    + A link to the transcript is posted in the log channel the server administrator chose. The page behind that link is shown from Discord's file storage and is kept in server memory for up to 5 minutes. It is never saved to our disk.
    + Every transcript page has a "Request deletion" button that opens our support server, where a deletion request can be made.
    + Anyone with the link can open the transcript, so the link should only be shared with trusted staff. Links do not show any Discord IDs.
    + Transcripts are only used to let a server's staff review the ticket. They are not read by us except to help with a support or deletion request.

<br>

+ `Matchmaking (optional, created by the member)` : If you create a matchmaking profile with `/matchmaking profile create`, the following is stored:
    + `User ID` and `Guild ID`
    + The details you chose to enter: gender, age, continent, sexuality, relationship status, what you are looking for, and a short bio
    + `Search cooldown` times, to limit how often searches are made
    + You can remove your profile at any time with `/matchmaking profile delete`. It is also deleted automatically if you leave the server.

<br>

+ `Auto Emoji Reactions, Auto Message Delete and Sticky Messages` : `Guild ID`, `Channel ID`, the emoji or sticky text and the delete timer are stored. The content of members' messages is not stored.

<br>

## Security

We value your trust in providing us your information, and we strive to use commercially acceptable means of protecting it. Data is held on a private server with restricted access and is encrypted at rest. Links to transcripts do not show any Discord IDs. However, no method of transmission over the internet or method of electronic storage is 100% secure and reliable, and we cannot guarantee its absolute security.

<br>

## Data Retention

Server settings are kept for as long as Iko is in the server. When Iko is removed from a server, the settings tied to that server are deleted. Temporary entries, such as open tickets and pending verifications, are deleted as described above.

<br>

## Data Deletion

If you would like your data deleted, please contact us at our [support server](https://discord.gg/X7bZffdsQt). The following applies:

+ **Matchmaking profile** : Use `/matchmaking profile delete`, or contact us.
+ **Ticket transcripts** : Contact us in the support server with the transcript link and we will delete the transcript.
+ **Server data** : An administrator can remove Iko, which deletes all data tied to that server.

Please note that if you use a feature again after deletion, data collection resumes as normal based on your usage.

<br>

## Changes to This Privacy Policy

We may update this Privacy Policy from time to time. Changes will be effective immediately upon being posted. If you are a regular user of Iko, we recommend checking this Privacy Policy periodically. By using the bot, you consent to the collection, use, and transfer of your information in accordance with this Privacy Policy. If you do not agree to this Privacy Policy, please do not use the bot.

<br>

## Contact

If you have any questions or concerns about this Privacy Policy, please contact us at our [support server](https://discord.gg/X7bZffdsQt).
