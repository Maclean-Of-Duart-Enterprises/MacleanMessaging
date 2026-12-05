Maclean Messaging — Version 1.5.7

Standalone SMS, MMS, independent IMS/RCS, encrypted messaging, multi-account email and integrated audio communications for Android.

Developed by Maclean Of Duart Enterprises Corp.

Website: https://macleanofduartenterprises.com

License: GNU Affero General Public License v3.0 (AGPLv3)

---

1. Application overview

Maclean Messaging is an open-source, privacy-oriented Android communications application designed to consolidate conventional cellular messaging, independent internet-based messaging, multimedia communications and email into a single customizable interface.

The application operates primarily as a standalone SMS/MMS client, with optional multi-account email integration, independent IMS/RCS communications, OpenPGP encryption, integrated voice recording, audio playback, scheduled messaging and encrypted account configuration backups.

Maclean Messaging does not require Google Messages to perform its native SMS and MMS functions. It uses Android's underlying telephony framework and system messaging providers directly when assigned the default SMS application role.

Email and independent RCS services are optional. Email remains dormant until an account is enabled, allowing Maclean Messaging to function exclusively as a cellular messaging application when desired.

The application is designed without advertising, analytics, telemetry or mandatory developer-operated messaging servers.

---

2. Application specifications

- Application name: Maclean Messaging
- Version name: 1.5.7
- Version code: 10507
- Package identifier: com.macleanofduartenterprises.macleanmessaging
- Minimum Android version: Android 10
- Minimum Android API: 29
- Target Android API: 35
- Compile Android API: 35
- Native architecture: ARM64 / arm64-v8a
- Primary programming language: Kotlin
- Native programming language: C
- Java compatibility: Java 17
- Kotlin compiler: 1.9.24
- Android NDK: r27c
- Native build system: CMake 3.22.1
- Android Build Tools: 35.0.1
- Application license: GNU AGPLv3
- APK size: approximately 3.72 MB
- Root access: Not required for implemented application-level functionality
- Google Play Services: Not required
- Google Messages: Not required for SMS/MMS
- Advertising and analytics SDKs: None identified
- Mandatory Maclean-operated server: None

---

3. Standalone SMS messaging

Maclean Messaging implements native Android SMS communication without depending on another installed messaging application.

SMS capabilities

- Send and receive standard cellular SMS messages.
- Support single-part and multipart SMS.
- Automatically handle long messages requiring multiple SMS segments.
- Support Unicode characters and international alphabets.
- Support English, Russian and other Unicode-compatible message content.
- Send messages through a selected active SIM.
- Receive incoming SMS through Android's protected SMS delivery broadcasts.
- Display incoming and outgoing messages within their associated conversations.
- Maintain complete conversation history.
- Display message timestamps.
- Display available sending, sent, delivered and failed states.
- Track multipart SMS delivery results without prematurely marking incomplete transmissions as successful.
- Preserve delivery status when Android reports callbacks out of order.
- Automatically update conversations after sending.
- Support quoted replies.
- Support carrier-compatible text reactions.
- Forward existing messages.
- Resend editable copies of previously sent messages.
- Copy individual or selected messages.
- Export message text.
- Delete individual messages or selected conversations.
- Mark messages and conversations as read or unread.
- Send SMS without requiring an internet connection, subject to cellular service availability.

Default SMS application integration

Maclean Messaging implements Android's required default messaging application components, including:

- Default SMS role requests.
- SMS permission management.
- SMS delivery receivers.
- MMS WAP-push receivers.
- Standard Android messaging composition intents.
- Respond-via-message services.
- Protected SMS/MMS provider access.
- Default messaging role change detection.
- Messaging readiness diagnostics.
- Direct recovery actions for missing permissions or inactive SMS role ownership.

Android's telephony framework, modem and carrier services remain necessary. Maclean Messaging replaces the messaging application layer rather than the Android cellular subsystem.

---

4. Multimedia Messaging Service — MMS

Maclean Messaging includes its own carrier-aware MMS preparation, encoding, transmission, reception and attachment handling systems.

Supported MMS content

- Plain-text messages.
- Photographs.
- Images.
- Audio recordings.
- Voice messages.
- Videos.
- Documents.
- Other carrier-supported file attachments.
- Multiple attachments.
- Group multimedia messages.

Actual supported file types and transmission sizes depend on the selected carrier.

MMS transmission

The application prepares carrier-compatible MMS PDUs using MM1/WSP multipart encoding.

The implementation includes:

- Multipart/related message construction.
- SMIL presentation metadata.
- Unique Content-ID values.
- Content-Location attachment names.
- UTF-8 text encoding.
- Actual binary attachment inclusion.
- Accurate multipart header and data lengths.
- Carrier-specific message-size validation.
- SIM-specific transmission.
- Carrier callback handling.
- Outgoing message persistence.
- Failure reporting and review.

Outgoing attachments are incorporated into the encoded message rather than transmitted as inaccessible local URI placeholders.

MMS reception

Incoming MMS functionality includes:

- WAP-push notification processing.
- MMS Notification.ind decoding.
- Carrier message retrieval.
- Retrieve.conf PDU parsing.
- Attachment extraction.
- Character-set-aware text decoding.
- Sender and recipient extraction.
- Duplicate prevention.
- Durable incoming-message staging.
- Background retrieval.
- Retry handling for recoverable failures.
- Android MMS provider insertion.
- Incoming-message notifications.
- Local attachment fallback for incompatible vendor MMS providers.

MMS attachment limits

The application maintains a 2 MiB source attachment envelope for conventional carrier MMS.

This does not mean every carrier accepts 2 MiB MMS messages. The complete encoded message must also fit the selected carrier's actual MMS limit, which may be substantially smaller.

Carrier restrictions can include:

- Maximum encoded message size.
- Maximum image dimensions.
- Supported media types.
- Network availability.
- Carrier APN configuration.
- Multimedia Messaging Service Center restrictions.

MMS transmission uses Android's carrier-managed mobile-data and APN mechanisms.

---

5. Intelligent MMS image preparation

Maclean Messaging includes an adaptive image preparation system that adjusts outgoing photographs to the selected SIM's MMS requirements.

Capabilities include:

- Reading carrier-advertised MMS size limits.
- Reading carrier-advertised maximum image dimensions.
- Measuring the encoded message's fixed overhead.
- Reserving space for text, recipients, SMIL and multipart headers.
- Preserving compatible small images when possible.
- Sampling large images during decoding to reduce memory usage.
- Automatically reducing image dimensions.
- Progressively adjusting JPEG compression quality.
- Handling portrait and landscape photographs.
- Calculating attachment budgets when multiple parts are included.
- Validating the final encoded MMS size before transmission.
- Reporting an actionable error when the message cannot fit the carrier envelope.

This system avoids submitting knowingly oversized MMS messages and unnecessarily compressing images that already satisfy the carrier's requirements.

---

6. Per-SIM MMS maximum-size diagnostic

Available under Settings → MMS maximum-size test.

The diagnostic examines each active SIM independently.

It reports:

- Carrier-advertised maximum MMS size.
- Application MMS source envelope.
- Maximum synthetic attachment size.
- Complete encoded PDU size.
- Recommended attachment ceiling.
- Carrier image-dimension limits.

The diagnostic uses the application's actual MMS encoder to calculate the available attachment budget.

No test messages are transmitted. The diagnostic itself does not incur carrier messaging charges.

Carrier servers may impose additional unpublished limits, so successful real-world delivery still requires a live message test.

---

7. Group SMS and MMS conversations

Maclean Messaging supports multiple-recipient composition and dedicated group MMS conversation handling.

Group MMS capabilities include:

- Selecting multiple recipients.
- Preserving sender and recipient information.
- Processing From, To, Cc and Bcc MMS address records.
- Creating conversations from the complete remote participant set.
- Preventing group messages from being incorrectly merged into one-to-one conversations.
- Excluding the device's own identified SIM numbers from remote participant lists.
- Preserving group membership when replying.
- Preserving recipients when recording voice replies.
- Preserving recipients when resending.
- Supporting group notification quick replies.
- Displaying saved contact names instead of raw phone numbers when available.
- Displaying phone numbers when no matching contact exists.

Group MMS behavior remains dependent on carrier support and the recipient devices' messaging implementations.

---

8. Dual-SIM and subscription management

The application supports Android devices with multiple active cellular subscriptions.

Features include:

- Detecting available SIM subscriptions.
- Displaying available SIM identities.
- Selecting the sending SIM.
- Maintaining the selected SIM in drafts and scheduled messages.
- Using subscription-specific Android SmsManager instances.
- Reading MMS carrier configuration independently for each SIM.
- Performing per-SIM MMS capacity diagnostics.
- Identifying the device's own available telephone numbers.
- Using SIM information when resolving group participants.
- Associating independent RCS provider profiles with SIM subscriptions.
- Reporting unavailable or removed SIM configurations.

Scheduled messages do not silently switch to another sending identity when the originally selected SIM becomes unavailable.

---

9. Independent IMS/RCS messaging

Maclean Messaging includes an opt-in independent-provider IMS/RCS implementation alongside its conventional SMS and MMS systems.

RCS stands for Rich Communication Services. IMS stands for IP Multimedia Subsystem.

The implementation uses SIP signaling internally for IMS registration and session management. It does not require a separate conventional SIP/VoIP calling account or the installation of Maclean Phone.

The RCS subsystem is designed to communicate with compatible, authorized, independently configured providers without requiring Google Jibe or Google Messages.

RCS provider configuration

- Multiple independent provider profiles.
- Per-SIM provider association.
- Provider hostname and port configuration.
- IMS public identity configuration.
- Authentication identity configuration.
- Manual authentication credentials.
- Configurable registration lifetime.
- Wi-Fi connectivity mode.
- Cellular connectivity mode.
- Automatic network selection.
- Configurable fallback policy.
- Conference-focus configuration for group messaging.
- Configurable file-transfer ceiling.
- Provider connection diagnostics.
- Registration and connection status.
- Android Keystore-protected credential storage.
- Encrypted provider configuration backup.

IMS registration

The source implements:

- Active SIP REGISTER requests.
- Authenticated registration.
- SHA-256 Digest authentication.
- Authentication challenge processing.
- Registration renewal.
- Deregistration.
- Persistent foreground connection management.
- Network-transition reconnection.
- Registration recovery following eligible device or application restarts.
- Explicit registration-state reporting.
- Selected-SIM cellular network binding.
- Secure TLS connections.

RCS signaling and protocol handling

The implementation includes:

- SIP REGISTER.
- SIP OPTIONS.
- SIP MESSAGE.
- SIP INVITE.
- SIP ACK.
- SIP BYE.
- SIP response demultiplexing.
- Incoming request handling.
- CPIM message encoding and decoding.
- SDP session negotiation.
- MSRP message transport.
- Multipart recipient-list processing.
- Capability parsing.
- Message and session identifiers.
- Bounded protocol parsing.
- Duplicate-message prevention.

RCS text messaging

The independent-provider implementation includes:

- Outgoing CPIM pager-mode text.
- Incoming CPIM pager-mode text.
- Outgoing MSRP session text.
- Incoming MSRP session text.
- Unicode message content.
- Persistent RCS message history.
- Durable outgoing message queues.
- Retry backoff.
- RCS-labelled notifications.
- RCS notification quick replies.
- Dedicated RCS conversation pages.
- Integrated transport selection.

RCS group messaging

The source includes:

- Conference-focus group invitations.
- Multipart recipient-list handling.
- Group session negotiation.
- Group conversation persistence.

A compatible provider conference-focus service is required for live group messaging.

---

10. RCS multimedia and large-file transfers

Maclean Messaging implements direct MSRP-based file transfers using RFC 4975 and RFC 5547 mechanisms.

Supported attachment categories include:

- Photographs.
- Images.
- Videos.
- Voice recordings.
- Audio files.
- Documents.
- Other provider-accepted MIME types.

Configurable RCS file limits

- Minimum configurable application ceiling: 20 MiB.
- Default application ceiling: 100 MiB.
- Maximum hard safety ceiling: 2 GiB.

These are application configuration limits, not guaranteed carrier or recipient transfer capacities.

A compatible provider or recipient may negotiate a smaller maximum.

File-transfer systems

- Streamed file transmission.
- Acknowledged 64 KiB transfer chunks.
- Durable transfer-progress storage.
- Transfer identifiers.
- Resume-offset handling.
- Retry limits.
- Retry backoff.
- App-private file staging.
- Attachment metadata sanitization.
- Negotiated file-size enforcement.
- SHA-256 integrity verification.
- Duplicate-transfer prevention.
- Transfer failure reporting.
- Incoming attachment handling.
- Opening received attachments.

Streaming prevents the application from needing to load an entire large file into memory before transmission.

The supplied implementation documentation records a successful 20 MiB loopback MSRP transfer using 320 acknowledged 64 KiB chunks, with matching SHA-256 checksums.

This verifies the tested transfer implementation, not universal live carrier compatibility.

---

11. Messaging transport selection

Maclean Messaging provides explicit transport selection within supported message composers.

Available choices include:

- Automatic.
- SMS/MMS.
- RCS.

The application separates conventional carrier messaging from its independent RCS transport.

Automatic transport behavior

- Conventional SMS/MMS remains available when RCS is disabled.
- RCS can be selected for compatible independent-provider communication.
- Attachments exceeding the 2 MiB conventional MMS source envelope remain on the RCS transfer path when Automatic selects that route.
- Large RCS attachments are not silently redirected into conventional MMS.
- RCS-only transfers do not unnecessarily request the default SMS role.
- Provider-specific file ceilings are enforced.
- RCS transfers can remain queued while registration reconnects.
- Encrypted or encryption-required messages are not silently downgraded into unencrypted fallback messages.

The selected transport and relevant attachment restrictions are displayed within the messaging interface.

---

12. RCS operational limitations

Maclean Messaging's independent IMS/RCS implementation should not be confused with a fully certified, universally interoperable GSMA Universal Profile client.

The following limitations remain:

- Automatic carrier-specific RCS provisioning is not fully implemented.
- Carrier-owned IMS-AKA authentication requires authorized Android and carrier access.
- Carrier Universal Profile User Capability Exchange is not fully implemented.
- SIP OPTIONS capability discovery is implemented but is not equivalent to complete carrier UCE.
- Providers requiring proprietary Google Jibe infrastructure are not supported through an included Jibe integration.
- Providers requiring an authorized GSMA HTTP content-upload service may not support the application's direct MSRP transfer mechanism.
- Live group messaging requires a compatible conference-focus service.
- Live MSRP transfer requires a reachable compatible peer or relay.
- Incoming sessions requiring unsolicited passive inbound mobile sockets are rejected rather than weakening network security.
- Complete interoperable IMDN delivery/read receipt exchange remains unfinished.
- RCS typing indicators remain unfinished.
- Ordinary SIP/VoIP calling is not an implemented Maclean Messaging feature.
- Universal Android-to-iPhone RCS interoperability has not been established.
- Physical-device and live carrier/provider validation remain necessary.

The application does not bypass carrier authentication or Android security restrictions.

A successful SIP registration or provider acceptance response is not automatically proof that a message reached the recipient's handset.

---

13. Multi-account email integration

Maclean Messaging includes an independent multi-account email client.

Email functionality remains optional and can operate independently of the Android default SMS role.

Account management

- Add email accounts.
- Edit existing accounts.
- Remove accounts.
- Enable or disable individual accounts.
- Enable or disable synchronization per account.
- Select a default sending account.
- Configure account display names.
- Configure email addresses.
- Configure authentication usernames.
- Configure account colors.
- Configure email signatures.
- Configure incoming and outgoing servers independently.
- Test server connectivity.
- Display synchronization success and failure information.
- Select an email account when composing messages.
- Filter the inbox by email account.

Supported email protocols

- IMAP.
- SMTP.
- Direct TLS connections.
- STARTTLS.
- Password authentication.
- Application-specific passwords.
- OAuth2 Authorization Code with PKCE.
- XOAUTH2 authentication.
- Capability-aware SASL PLAIN authentication.
- Capability-aware SASL LOGIN authentication.

Provider presets

- Gmail.
- Microsoft email services.
- Yahoo.
- Fastmail.
- Manually configured compatible IMAP/SMTP providers.

OAuth providers may require application-specific client registrations and authorized deployment credentials.

The optional Gmail email configuration does not introduce Google Messages, Google Jibe or Google Play Services as messaging dependencies.

---

14. Email composition and communication

Email composition supports:

- New email.
- Reply.
- Reply All.
- Forward.
- Editable resend.
- From account selection.
- To recipients.
- Cc recipients.
- Bcc recipients.
- Multiple recipients.
- Subject lines.
- Message bodies.
- Email signatures.
- File attachments.
- Audio attachments.
- Unicode content.
- Contact autocomplete.
- Contact selection.
- Draft saving.
- Scheduled sending.
- OpenPGP encryption options.

The application constructs appropriate email headers, including Message-ID, In-Reply-To and References, to maintain conversation relationships.

Outgoing email attachments are retained separately from temporary draft and Outbox copies, reducing the risk that deleting an Outbox record makes an already-sent attachment unavailable.

---

15. Email synchronization and organization

Email synchronization includes:

- Manual account synchronization.
- Manual synchronization of all enabled accounts.
- Periodic background synchronization.
- Complete initial INBOX UID retrieval.
- Bounded batch downloads.
- Incremental synchronization of missing messages.
- Lightweight read/unread metadata synchronization.
- Local message persistence.
- Account-specific conversation storage.
- Synchronization recovery.
- Credential-safe error reporting.
- Last successful synchronization information.
- Avoidance of rapid retry loops for permanent authentication failures.

The application removes the previous 250-message initial synchronization restriction.

Email message management

- Open complete email conversations.
- Mark individual emails as read.
- Mark individual emails as unread.
- Mark selected emails as read or unread.
- Synchronize IMAP Seen flags.
- Delete synchronized email through IMAP Deleted and EXPUNGE operations.
- Maintain local deletion tombstones.
- Forward emails.
- Resend editable copies.
- Copy message text.
- Export readable message text.
- Open and save attachments.
- Archive and unarchive conversations locally.
- Pin and unpin conversations locally.

Local Archive is an application organization feature. It does not move messages into a server-side IMAP Archive folder.

The application does not claim complete synchronization of every server-side email folder.

---

16. Email decoding and formatting

Maclean Messaging includes MIME processing and email body formatting systems intended to produce readable email content.

Supported processing includes:

- Plain-text email.
- HTML email conversion.
- Multipart MIME messages.
- MIME attachments.
- Base64 transfer encoding.
- Quoted-printable transfer encoding.
- Unicode subject decoding.
- Unicode sender and recipient header decoding.
- Character-set-aware body processing.
- UTF-8 outgoing messages.
- HTML entity processing.
- Readable text extraction.
- Detection of incorrectly classified HTML/CSS content.
- Removal of unwanted stylesheet content.
- Removal of script content from displayed message text.
- Formatting corrections for previously downloaded email.

HTML-heavy commercial and transactional emails are converted into readable content rather than displaying their underlying CSS styling instructions as ordinary message text.

The application is primarily a readable email client and does not claim complete browser-equivalent rendering of every HTML email design.

---

17. Integrated voice-message recording

Maclean Messaging includes its own voice-message recording system.

Recording controls

- Hold-to-record interaction.
- Slide-left cancellation.
- Slide-up recording lock.
- Pause recording.
- Resume recording.
- Recording-duration display.
- Preview before sending.
- Attach recording to a message.
- Save recording within a draft.
- Schedule a message containing a recording.
- Send recorded audio through compatible messaging transports.

Default recording format

- Container: Ogg.
- Audio codec: Opus.
- Channels: Mono.
- Sample rate: 48 kHz.
- Approximate bitrate: 32 kbps.

If the Android device does not support the required public Opus recording configuration, the application can fall back to M4A/AAC recording.

The compact default recording format helps reduce voice-message file sizes.

Ordinary audio attachments are handled separately and are not automatically converted into the voice-recording format.

---

18. Integrated audio player — Version 1.5.7

Version 1.5.7 extends the existing voice-message player into a more general integrated audio attachment player.

Received and sent audio attachments can be played directly inside supported conversations without requiring a separate audio player application.

Playback features

- Tap-to-play audio.
- Integrated playback controls.
- Play and pause.
- Seekable waveform.
- Elapsed playback time.
- Total duration display.
- Playback position seeking.
- Normal 1× playback speed.
- 1.5× playback speed.
- 2× playback speed.
- Shared playback management.
- Playback pause when the application leaves the foreground.
- Safe player resource release.
- A 15-second media preparation timeout.
- Safe detachment of MediaPlayer callbacks during release.
- Explicit external application opening for email audio.
- Existing MMS audio attachment actions retained.

Recognized audio formats

- AAC.
- AMR.
- CAF.
- FLAC.
- M4A.
- MP3.
- Ogg.
- Opus.
- WAV.
- 3GA.
- Android-recognized audio MIME types.
- Supported application/Ogg MIME types.

Audio recognition does not guarantee that every Android device contains a compatible decoder for every possible codec/container combination.

Actual playback uses Android's media capabilities.

The player incorporates lifecycle safeguards derived from the Maclean Recorder implementation.

No additional external audio player dependency, tracker, analytics service or network endpoint was introduced by the 1.5.7 update.

---

19. Multimedia attachment management

The application supports attachment management throughout compatible SMS/MMS, email and independent RCS workflows.

Capabilities include:

- Select files through Android's document picker.
- Attach photographs.
- Attach audio.
- Attach videos.
- Attach documents.
- Select multiple files.
- Preview supported images.
- Display attachment names.
- Display available file information.
- Open attachments.
- Save attachments to device storage.
- Share attachments with other applications.
- Forward attachments.
- Remove attachments from drafts.
- Manage existing draft attachments.
- Preserve attachment bytes when format conversion is unnecessary.
- Stage files in app-private storage.
- Detect missing or inaccessible files.
- Report attachment preparation failures.
- Enforce applicable transport-specific limits.

MMS images may be resized or recompressed to satisfy carrier restrictions. Ordinary audio and file attachments retain their original bytes where supported.

---

20. Unified inbox and conversation interface

Maclean Messaging provides a unified communications interface for enabled messaging systems.

Inbox capabilities

- Combined SMS/MMS and optional email inbox.
- Integrated access to independent RCS conversations and history.
- Conversation previews.
- Contact-name resolution.
- Unread-message indicators.
- Conversation timestamps.
- Search.
- Sorting.
- Filtering.
- Account-specific email views.
- Local archived conversation views.
- Pinned conversation prioritization.
- Individual and bulk management.
- Compact conversation action menus.
- Complete conversation history.

Search

Searchable content includes:

- Message text.
- Contact names.
- Telephone numbers.
- Email addresses.

Filtering

- All messages.
- SMS/MMS.
- Email.
- All enabled email accounts.
- Individual email accounts.
- Saved contacts.
- Non-contacts.

Individual email-account selection can persist across application launches.

Sorting

Supported sorting options include:

- Newest first.
- Oldest first.
- Contact name or address.
- Message content.
- Unread state.
- Transport type.
- Contact status.
- Email account alphabetically.

Pinned conversations retain priority within the applicable filters and sorting rules.

---

21. Conversation and message management

Individual and bulk management capabilities include:

- Select conversations.
- Select individual messages.
- Long-press to enter selection mode.
- Tap additional rows to select or deselect them.
- Exit selection mode using Back.
- Automatically exit selection mode when the final selected item is deselected.
- Delete.
- Forward.
- Copy.
- Export readable UTF-8 message text.
- Mark as read.
- Mark as unread.
- Archive.
- Unarchive.
- Pin.
- Unpin.
- Resend editable copies.
- View available message details.

Permanent selection checkboxes are avoided in the ordinary conversation interface.

Links and attachments remain interactive outside selection mode.

---

22. Inline message replies

Maclean Messaging provides an integrated reply composer directly inside supported conversations.

The reply panel includes:

- Message text entry.
- Send button.
- Attachment selection.
- Voice-message recording.
- SIM selection.
- Transport selection.
- Draft persistence.
- Scheduling access.
- Quoted replies.
- Compatible text reactions.

Users do not need to leave an existing SMS/MMS conversation to compose an ordinary reply.

Configurable reply position

Available under Display & appearance:

- Top of conversation.
- Bottom of conversation.

The selected position is independently saved for the Sleek and Utility display profiles.

Android keyboard and navigation insets keep the reply controls accessible above a docked on-screen keyboard.

Immediate outgoing messages

When Send is selected, the application displays a temporary outgoing Sending message immediately.

The temporary row is subsequently replaced by the authoritative stored message after dispatch.

The user does not need to send a second message, manually refresh or reopen the conversation to see the outgoing message.

---

23. Drafts and Outbox

Maclean Messaging includes persistent device-local draft and outgoing-message management.

Draft contents

- Message text.
- Email subject.
- Recipients.
- To, Cc and Bcc fields.
- Selected SIM.
- Selected email account.
- Reply context.
- Forward context.
- Available attachments.
- Voice recordings.
- Applicable encryption selection.

Draft operations

- Automatic saving during editing.
- Saving when leaving the active application screen.
- Explicit Save draft.
- Save draft and close.
- Reopen existing drafts.
- Edit recipients and message content.
- Manage attachments.
- Copy message text.
- Paste clipboard content.
- Select all message text.
- Discard draft.
- Send immediately.
- Schedule transmission.

Drafts and scheduled messages are stored locally. They are not automatically synchronized with server-side email Drafts folders.

---

24. Scheduled messaging

The application supports scheduling for conventional SMS, MMS, group MMS, voice/file attachments and email.

Scheduling features

- Native Android date picker.
- Native Android time picker.
- Device 12-hour or 24-hour time preference.
- Time-zone-aware scheduling.
- Rejection of past scheduling times.
- Persistent scheduled-message records.
- Scheduled-message editing.
- Rescheduling.
- Cancellation.
- Send-now override.
- Retention of cancelled items as drafts where applicable.
- Device restart recovery.
- Application update recovery.
- Review of failed transmissions.
- Editable resend.

Scheduling reliability

The scheduling system includes:

- Atomic database claims.
- Duplicate-dispatch prevention.
- Recovery of interrupted sends.
- Due-time validation.
- Selected account and SIM validation.
- Network availability checks.
- Explicit failure reporting.
- Protection against automatically resending ambiguous interrupted transmissions.

Android background execution restrictions, exact-alarm permissions, network availability, carrier availability and device power management can delay scheduled transmission.

A scheduled time is a requested dispatch time, not an unconditional delivery guarantee.

---

25. Contacts integration

Maclean Messaging integrates with Android's aggregated Contacts provider.

Capabilities include:

- Read saved contacts.
- Resolve telephone numbers to contact names.
- Resolve email addresses to contact identities.
- Display available contact photographs.
- Search contacts.
- Refresh contact information.
- Access Android contact creation.
- Access Android account synchronization settings.
- Autocomplete recipients by name.
- Autocomplete telephone numbers.
- Autocomplete email addresses.
- Select multiple SMS/MMS recipients.
- Select email To, Cc and Bcc recipients.
- Resolve group participant names.
- Display saved contact names in notification titles.

The application prioritizes contact names over raw telephone numbers whenever a matching saved contact exists.

A short-lived bulk contact index reduces repeated Contacts-provider queries and improves inbox performance.

---

26. Android sharing and application integration

Maclean Messaging registers as an Android sharing target.

Supported sharing workflows include:

- Receive shared text.
- Receive a shared attachment.
- Receive multiple shared attachments.
- Compose SMS/MMS from shared content.
- Compose email from shared content when email is enabled.
- Safely import files using temporary Android URI permissions.
- Share received attachments with other applications.
- Open supported files through compatible installed applications.
- Save attachments using Android document-storage interfaces.

Standard Android messaging URI schemes include:

- sms:
- smsto:
- mms:
- mmsto:

These standard entry points allow integration with compatible Android applications, including phone and contact applications.

---

27. OpenPGP end-to-end encryption

Maclean Messaging includes optional OpenPGP encryption for supported SMS, MMS and email communication.

The encryption system is implemented using open-source cryptographic libraries.

Cryptographic identity

- Local identity generation.
- Ed25519 certification and signing keys.
- X25519 encryption keys.
- Password-protected private-key storage.
- Android Keystore-protected password handling.
- App-private key storage.
- Public-key sharing.
- Contact public-key import.
- Contact public-key removal.
- Fingerprint display.
- Manual fingerprint verification.
- Password-protected private-key backup.
- Private-key restoration.

Private identities are generated on the user's device rather than distributed as shared embedded private keys.

Encryption policies

Three encryption policies are available:

Encrypt when possible

The application encrypts supported messages when the user has created an identity and every required recipient has an available public key.

This is the fresh-install default.

Require encryption

The application stops transmission when required encryption cannot be applied.

It does not silently send the protected message as ordinary plaintext.

Always unencrypted

Messages are transmitted without OpenPGP encryption for compatibility with conventional messaging recipients.

Supported full composers allow the user to follow the global policy or override it for the individual draft.

---

28. Encrypted SMS, MMS and email

Encrypted SMS

- OpenPGP-armored message content.
- Encryption to compatible recipient public keys.
- Sender-key inclusion for local readability of sent encrypted messages.
- Decryption of supported incoming encrypted content.
- Identification of locked or damaged protected content.

Encrypted SMS remains subject to conventional SMS segmentation and carrier restrictions.

Encrypted MMS

- OpenPGP-armored text.
- Binary OpenPGP attachment encryption.
- Encryption for supported multiple-recipient messages when the required keys are available.
- Decryption of compatible protected attachments.
- Protection against silent unencrypted downgrade.

Encrypted email

- RFC 3156 PGP/MIME.
- OpenPGP message protection.
- Autocrypt public-key discovery.
- Compatible encrypted email composition.
- Compatible encrypted email decoding.
- Sender and recipient key handling.

Encryption limitations

OpenPGP protects supported message content, not every aspect of communication metadata.

Depending on the transport, visible metadata can include:

- Sender identity.
- Recipient identity.
- Telephone numbers.
- Email addresses.
- Email subjects.
- Timestamps.
- Carrier routing information.
- Message size.
- Transport headers.

Recipients must have compatible OpenPGP capabilities to read encrypted content.

The presence of OpenPGP support does not mean that all ordinary SMS, MMS, email or RCS messages are automatically end-to-end encrypted.

The independent RCS subsystem does not claim complete GSMA-standard RCS end-to-end encryption interoperability.

---

29. Credential security

Maclean Messaging uses Android Keystore-backed encryption for sensitive application credentials.

Protected information includes applicable:

- Email passwords.
- Email application-specific passwords.
- OAuth credentials.
- Independent RCS provider passwords.
- OpenPGP private-key password copies required for background operations.

Credential protection includes:

- AES/GCM authenticated encryption.
- App-private storage.
- Dedicated credential aliases.
- Keystore-managed encryption keys.
- Credential-safe diagnostic reporting.
- Separation of protected secrets from ordinary account configuration.

The application disables Android's automatic application backup through its manifest and instead provides an explicit password-encrypted settings backup system.

---

30. Encrypted account settings backup and restoration

Available under Settings:

- Account settings backup → Export backup.
- Restore account settings → Import backup.

The backup system allows users to recover application appearance and account configurations after reinstalling the application or losing local settings.

Included configuration

- Application appearance preferences.
- Display theme.
- Sleek and Utility profile settings.
- Custom colors.
- Fonts.
- Text formatting.
- Message shapes.
- Layout preferences.
- Supported stored sorting preferences.
- Background image, within the backup size limit.
- Email account display names.
- Email addresses.
- Incoming server configuration.
- Outgoing server configuration.
- Server ports.
- TLS/STARTTLS selections.
- Authentication usernames.
- Authentication methods.
- Available email passwords.
- Available OAuth credentials.
- OAuth endpoint configuration.
- Email account colors.
- Email signatures.
- Default sending account.
- Account enablement.
- Account synchronization preferences.
- Independent RCS provider profiles.
- Per-SIM RCS configuration.
- Available app-owned RCS credentials.
- RCS group-focus configuration.
- RCS file-transfer limits.

Backup encryption

- AES-256-GCM authenticated encryption.
- PBKDF2-HMAC-SHA256 key derivation.
- 600,000 PBKDF2 iterations.
- Random 16-byte salt.
- Random 12-byte initialization vector.
- Minimum export password length of 12 characters.
- Authenticated backup format.
- Backup schema validation.
- Account configuration validation.

Backup format

Default filename:

Maclean-Messaging-settings.mmbackup

Maximum backup envelope: 32 MiB.

Included background photograph limit: 16 MiB.

Restoration behavior

- Import encrypted settings files.
- Validate the backup password.
- Validate supported backup schema versions.
- Restore appearance preferences.
- Restore supported background photographs.
- Merge matching email accounts.
- Restore account credentials into Android Keystore-backed storage.
- Restore enabled default sending accounts.
- Restore independent RCS provider configuration.
- Reconcile email synchronization.

Backup exclusions and limitations

The account settings backup is not a complete application data or message-history backup.

It does not include:

- Complete SMS/MMS message history.
- Complete email message history.
- Complete RCS message history.
- OpenPGP private identities.
- Carrier-owned IMS-AKA authentication material.
- Android system permissions or default application role grants.

OpenPGP private identities must be backed up separately using the encryption settings.

Expired or revoked OAuth credentials may require reauthorization.

The restore process validates configuration before applying it, but it is not fully atomic across all files, databases, preferences and credential stores. A storage failure during restoration can result in partial restoration.

---

31. Display themes

Maclean Messaging provides three primary display themes under Settings → Display & appearance:

- System default.
- Light.
- Dark.

System default follows the Android device's appearance configuration.

The selected theme applies across supported application-rendered components, including:

- Inbox.
- Conversation pages.
- Settings.
- Message bubbles.
- Cards.
- Panels.
- Text fields.
- Editors.
- Buttons.
- Spinners.
- Drop-down rows.
- Recipient suggestions.
- Toolbars.
- Menus.
- Status bar.
- Navigation bar.

High contrast remains available independently of the primary display theme.

---

32. Sleek and Utility display profiles

Maclean Messaging includes two independently configurable interface profiles.

Sleek profile

Designed around softer spacing, rounded controls and visually separated messages.

Default characteristics:

- Comfortable spacing.
- Rounded message bubbles.
- Rounded cards.
- Oval controls.
- 84% message width.
- Two inbox preview lines.
- Soft elevation.
- No hard outlines.
- 12% sent-message accent tint.

Utility profile

Designed around a compact, direct and functional presentation.

Default characteristics:

- Compact spacing.
- Soft-corner message bubbles.
- Soft-corner cards.
- Square controls.
- 92% message width.
- Two inbox preview lines.
- Visible outlines.
- No elevation.
- No sent-message tint.

Both profiles retain their own settings.

Resetting one profile does not erase the other profile's configuration.

---

33. Interface customization

Message bubble shapes

- Square.
- Soft corners.
- Rounded.
- Oval.

Card and panel shapes

- Square.
- Soft corners.
- Rounded.
- Oval.

Button and control shapes

- Square.
- Soft corners.
- Rounded.
- Oval.

Interface density

- Compact.
- Comfortable.
- Spacious.

Additional customization

- Message width from 70% to 100%.
- One to four inbox preview lines.
- Adjustable text size.
- Optional outlines.
- Optional elevation and shadows.
- Sent-message accent tint from 0% to 35%.
- Background transparency controls.
- Panel opacity controls.
- Background image strength.
- Custom background colors.
- Custom surface colors.
- Custom accent and toolbar colors.
- Custom text colors.
- Coordinated color palettes.
- Live appearance preview.
- Configurable message reply position.

---

34. Font and text-format customization

Maclean Messaging provides twelve Android system font choices.

Font families

1. System sans.
2. Serif.
3. Monospace.
4. Condensed.
5. Cursive — Script.
6. Cursive — Casual.
7. Calligraphy — Classic.
8. Calligraphy — Flourished.
9. Special — Small caps.
10. Special — Slab serif.
11. Special — Light.
12. Special — Heavy.

Text formats

- Regular.
- Bold.
- Italic.
- Bold italic.

Font and format selections are independently retained within the Sleek and Utility profiles.

The application uses Android-provided font families rather than requiring remote font downloads.

If a device manufacturer omits a particular named font family, Android may substitute a compatible system font.

Semantic heading emphasis remains distinguishable when global text formatting is applied.

---

35. Custom photograph backgrounds

Users can personalize the messaging interface using locally selected photographs.

Capabilities include:

- Select a background photograph.
- Preview the selected photograph.
- Enable the photograph.
- Disable the photograph without necessarily deleting it.
- Replace the photograph.
- Remove the photograph.
- Adjust background strength.
- Adjust panel transparency.
- Preserve the background during navigation.
- Preserve the background during message refresh.
- Restore supported photographs through encrypted settings backup.

Selected photographs are copied into app-private storage rather than relying indefinitely on temporary external document permissions.

Image sampling and caching reduce memory usage.

High contrast can intentionally hide the background photograph to maintain readability.

---

36. Message contour rendering and contrast

Maclean Messaging includes custom shape-aware message rendering.

Capabilities include:

- Shape-aware content insets.
- Per-line contour calculations.
- Text wrapping around rounded boundaries.
- Improved wrapping of long links.
- Hyphenation support.
- Shape-aware placement of headings and timestamps.
- Preservation of clickable links.
- Prevention of text clipping against curved message boundaries.

Contrast protection

The display system validates text colors against relevant background, surface and sent-message tint colors.

A WCAG-style 4.5:1 contrast threshold is used when selecting readable fallback colors.

Version 1.5.6 corrected message-body rendering that could otherwise display black text against dark message backgrounds.

The correction preserves:

- Dark and light themes.
- Custom fonts.
- Message shapes.
- User-selected colors where readable.
- Link visibility.
- Existing layout settings.

---

37. Notification management

Maclean Messaging provides configurable notifications for supported communication systems.

Notification settings

- Master notification enablement.
- SMS/MMS notifications.
- Email notifications.
- Persistent unread notifications.
- Message content previews.
- SMS/MMS quick replies.
- Clearing current notifications.
- Android notification permission access.
- Android notification channel configuration.

Notification behavior

- Display available contact names.
- Display incoming-message previews when enabled.
- Track unread email counts by account.
- Update existing notifications rather than unnecessarily duplicating them.
- Clear applicable notifications when conversations are read.
- Clear applicable notifications when messages are answered.
- Preserve dismissed nonpersistent email notifications until new mail arrives.
- Provide RCS-labelled notifications.
- Provide supported RCS quick replies.

Android retains final control over:

- Notification permissions.
- Channel sound.
- Vibration.
- Lock-screen visibility.
- Pop-up behavior.
- Notification badges.
- Device-specific background restrictions.

---

38. Performance and background processing

Maclean Messaging includes multiple performance optimizations intended to improve responsiveness when handling large conversation histories and multiple accounts.

Inbox performance

- Atomic last-known inbox snapshots.
- Immediate cached inbox presentation.
- Background authoritative refresh.
- Lightweight conversation summaries.
- Short-lived inbox caching.
- Bulk contact indexing.
- Reduced duplicate startup loading.
- Incremental row updates.

Conversation performance

- Complete SMS/MMS history loading without the previous 50-message ceiling.
- Native recycled message rows.
- Background message loading.
- Initial lightweight message headers.
- Deferred MMS attachment hydration.
- Bounded conversation caches.
- Email thread caching.
- Preservation of visible rows during refresh.
- Stale asynchronous result rejection.
- Scroll-position preservation.

Multimedia performance

- Visible-row attachment preparation.
- Sampled image decoding.
- Bounded image-preview caching.
- Background audio-duration probing.
- Background document metadata extraction.
- Background voice-recording finalization.
- Background photo processing.
- Duplicate-work prevention.

Background architecture

- Bounded background execution pools.
- Separate ordered carrier/provider commit processing.
- Durable incoming-message staging.
- Retry jobs.
- Scheduled-message jobs.
- Email synchronization jobs.
- Independent RCS foreground service.
- Provider-observer refresh suppression during internal read-state changes.

These systems reduce unnecessary UI-thread work while preserving message persistence and application responsiveness.

---

39. Message storage and persistence

Maclean Messaging uses separate storage mechanisms appropriate to each communication system.

SMS/MMS storage

- Android system SMS provider.
- Android system MMS provider.
- Canonical provider message and thread identifiers.
- Outgoing message insertion before carrier submission.
- Incoming message persistence.
- Attachment-part storage.
- Carrier status updates.
- Provider reconciliation.
- Local fallback attachment storage where necessary.

Email storage

- Local account records.
- Account-specific message records.
- Conversation identifiers.
- Attachment records.
- Synchronization metadata.
- Read/unread state.
- Local deletion tombstones.
- Separate sent attachment storage.

RCS storage

- Independent provider profiles.
- Local RCS conversation history.
- Incoming and outgoing message records.
- Durable outgoing queues.
- Transfer identifiers.
- Attachment staging.
- Transfer-progress records.
- Retry and failure information.

Additional local storage

- Drafts.
- Scheduled messages.
- Outbox records.
- Archive flags.
- Pin flags.
- Appearance preferences.
- Background photographs.
- Account configuration.
- Protected credentials.
- OpenPGP identity material.

---

40. Android permissions

Maclean Messaging declares permissions associated with its communications functionality.

These include:

- READ_SMS.
- WRITE_SMS.
- RECEIVE_SMS.
- SEND_SMS.
- RECEIVE_MMS.
- RECEIVE_WAP_PUSH.
- READ_PHONE_STATE.
- READ_PHONE_NUMBERS.
- READ_CONTACTS.
- RECORD_AUDIO.
- POST_NOTIFICATIONS.
- INTERNET.
- ACCESS_NETWORK_STATE.
- WAKE_LOCK.
- RECEIVE_BOOT_COMPLETED.
- SCHEDULE_EXACT_ALARM.
- FOREGROUND_SERVICE.
- FOREGROUND_SERVICE_REMOTE_MESSAGING.

These permissions support:

- Cellular messaging.
- Message-provider access.
- SIM identification.
- Contact resolution.
- Voice recording.
- Notifications.
- Email synchronization.
- Independent RCS connections.
- Scheduled messaging.
- Background recovery.

Some permissions and protected operations require explicit Android approval or default SMS role ownership.

The application does not bypass Android permission enforcement.

---

41. Privacy and network architecture

Maclean Messaging is designed to communicate directly with the services selected by the user.

These may include:

- Cellular carrier SMS infrastructure.
- Cellular carrier MMS infrastructure.
- Configured IMAP servers.
- Configured SMTP servers.
- Authorized OAuth endpoints.
- Independently configured IMS/RCS providers.
- Compatible MSRP peers or relays.

Privacy characteristics

- No advertising SDK identified.
- No analytics SDK identified.
- No telemetry dependency identified.
- No Google Jibe messaging SDK.
- No Firebase dependency.
- No Google Play Services dependency.
- No mandatory Maclean-operated intermediary server.
- No mandatory Google account for ordinary SMS/MMS.
- No remote font service.
- Local appearance configuration.
- Local message and attachment storage.
- Locally generated OpenPGP identities.
- Password-encrypted configuration backups.
- Keystore-protected account credentials.

Optional Gmail email functionality can contact Google-operated email and OAuth services when explicitly configured.

Carrier and email/RCS providers may independently retain communication metadata or message content according to their services and policies.

The absence of application tracking SDKs does not make third-party communications infrastructure anonymous.

---

42. Open-source architecture and dependencies

Maclean Messaging is distributed under the GNU Affero General Public License v3.0.

The application includes its license text and third-party notices.

Principal cryptographic dependencies

- PGPainless Core 2.0.4.
- Bouncy Castle OpenPGP 1.84.
- Bouncy Castle Provider 1.84.
- Bouncy Castle Utility 1.84.

Supporting dependencies

- JSR-305 3.0.2.
- SLF4J API 1.7.36.
- SLF4J NOP 1.7.36.

The NOP logging implementation does not provide an external logging or telemetry service.

Native communications components

The source includes selected open-source Doubango protocol components and IMSDroid reference material.

The native library is:

libmaclean_rcs.so

The application builds a selected native source subset rather than embedding the complete legacy IMSDroid application or importing a prebuilt proprietary communications engine.

The primary independent IMS/RCS connection and messaging implementation also contains Kotlin protocol components.

Native functionality

- IMS identity and URI validation.
- Selected SIP protocol support.
- CPIM validation.
- MSRP validation.
- JNI integration.
- Native input bounds checking.
- ARM64 compatibility.
- Stack-protector hardening.
- RELRO/NOW linker hardening.

Upstream components retain their applicable licensing and copyright notices.

The application does not claim that every third-party component is independently licensed under AGPLv3; individual components retain their respective licenses.

---

43. Build system and source compilation

The source archive contains the Android application source, native source, dependency libraries, build scripts, tests and technical documentation.

Build requirements

- Java 17.
- Android SDK Platform 35.
- Android Build Tools 35.0.1.
- Android NDK r27c.
- CMake 3.22.1.
- Kotlin compiler 1.9.24.
- Required command-line utilities.
- Existing release signing credentials for signed upgrades.

Build entry point

bash tools/build-release.sh

Build environment configuration

- ANDROID_SDK_ROOT
- KOTLIN_LIB
- KEYSTORE_PATH
- MACLEAN_STORE_PASSWORD
- MACLEAN_KEY_PASSWORD
- KEY_ALIAS

Optional build-directory and output-path variables are supported.

The release signing key and its passwords are not distributed in the source archive.

Pinned OpenPGP dependency JAR files and their SHA-256 checksum inventory are included under app/libs.

The native build is required to succeed rather than silently producing an APK without the expected RCS native library.

---

44. Version 1.5.7 release changes

Version 1.5.7 introduces integrated audio-message and attachment playback.

Changes include:

- Generalized existing voice-message playback.
- Direct playback of supported received MMS audio.
- Direct playback of supported sent MMS audio.
- Integrated email audio attachment playback.
- Audio MIME-type recognition.
- Recognition of common audio filename extensions.
- Recognition of common carrier and iPhone audio formats.
- Tap-to-play behavior.
- Seekable waveform controls.
- Elapsed-time and duration display.
- Playback-speed selection.
- Foreground lifecycle playback pause.
- Media preparation timeout.
- Safe player callback detachment.
- Improved player release handling.
- Retained external opening options.
- No additional playback dependency.
- No additional tracking code.
- No additional network endpoint.

The release retains the existing application identifier, SMS/MMS systems, email systems, independent RCS subsystem, account settings backup, encryption systems, appearance preferences and AGPLv3 licensing.

---

45. Major preceding release improvements

Version 1.5.6

- Corrected unreadable message-body text.
- Improved dark-theme contrast.
- Preserved custom display profiles and fonts.
- Retained existing messaging transports.

Version 1.5.5

- Added System default, Light and Dark display themes.
- Corrected unreadable toolbar and drop-down colors.
- Added contrast-aware fallback text colors.
- Extended encrypted backup to include display-theme preferences.

Version 1.5.4

- Separated conventional MMS and RCS attachment limits.
- Retained the 2 MiB MMS source envelope.
- Enforced a minimum configurable 20 MiB RCS ceiling.
- Retained the default 100 MiB RCS ceiling.
- Corrected Automatic transport routing for large attachments.
- Added transport selection to inline conversation replies.
- Prevented inappropriate MMS fallback for oversized RCS attachments.

Version 1.5.3

- Added independent IMS/RCS provider profiles.
- Added persistent IMS registration.
- Added incoming and outgoing CPIM text handling.
- Added MSRP session messaging.
- Added group session invitation support.
- Added streamed multimedia file transfers.
- Added RCS queues and local history.
- Added provider-specific credential protection.
- Extended encrypted account backups with RCS configuration.
- Integrated RCS transport selection into the messaging interface.

Version 1.5.2

- Improved bulk message selection.
- Added individual email-account filtering.
- Added email-account alphabetical sorting.
- Improved persistent background photographs.

Version 1.5.1

- Corrected HTML email body processing.
- Removed raw CSS and unwanted formatting from displayed email.
- Improved readable MIME body selection.

Version 1.5.0

- Added optional OpenPGP encryption.
- Added local cryptographic identity generation.
- Added public-key management.
- Added encrypted private-key backup.
- Added PGP/MIME email support.
- Added per-SIM MMS maximum-size diagnostics.

Version 1.4.3

- Corrected group MMS participant handling.
- Preserved group conversations.
- Prioritized saved contact names.
- Improved group replies and notifications.

Version 1.4.2

- Added immediate outgoing message presentation.
- Removed the need to reopen conversations after sending.
- Improved durable Outbox integration.

Versions 1.4.0–1.4.1

- Strengthened standalone default-SMS operation.
- Added explicit permission and role recovery.
- Improved background processing.
- Improved complete conversation loading.
- Improved message and attachment caching.

Earlier releases

Established the application's existing email client, native SMS/MMS systems, voice recording, scheduled messaging, notification controls, contacts integration, display customization, message organization and Android sharing capabilities.

---

46. Release verification

The supplied version 1.5.7 build verification report records:

- 66 successful host regression tests.
- Successful Kotlin/JVM compilation.
- Successful Java 17-compatible bytecode generation.
- Successful ARM64 native compilation.
- Successful native library linking.
- Successful Android resource linking.
- Successful APK archive validation.
- Successful four-byte APK alignment.
- Successful APK Signature Scheme v3 verification.
- One release signer.

The supplied APK contains:

- Compiled Android DEX application code.
- Android application manifest.
- Android resources.
- ARM64 native RCS library.
- AGPLv3 license text.
- Third-party notices.
- Signing-related archive entries.

APK identification

Filename:

Maclean-Messaging-1.5.7.apk

Exact size:

3,715,907 bytes.

SHA-256:

53c548d234f19e73e6b1449ce102d1727c8d4d5e76cd95430c6b986afab42dd8

Reported signing certificate SHA-256:

62ebb3c5d7d722b2e1174a4622f7593926204579084f94e11151ef606b32d136

The supplied APK checksum matches the release verification report.

Both the supplied source ZIP and APK passed archive integrity verification.

---

47. Installation and initial configuration

1. Install the Maclean Messaging APK on a compatible ARM64 Android device.
2. Open Maclean Messaging.
3. Assign Maclean Messaging as the default SMS application if cellular messaging is required.
4. Grant the applicable messaging permissions.
5. Grant contact access if contact-name resolution is desired.
6. Grant notification access.
7. Grant microphone access when using voice recording.
8. Select the desired display theme and appearance profile.
9. Configure email accounts if email functionality is desired.
10. Configure OpenPGP encryption if encrypted communication is desired.
11. Configure a compatible independent IMS/RCS provider if RCS functionality is desired.
12. Export an encrypted account settings backup after configuration.
13. Separately export the OpenPGP private-key backup if an encryption identity has been created.

Existing installations should ordinarily be upgraded without uninstalling when the application package and signing certificate match.

Uninstalling can remove app-private settings, credentials, drafts, email storage, RCS history and encryption identities.

An account settings backup does not replace a complete message-history backup.

---

48. Operational requirements and limitations

Maclean Messaging depends on the applicable Android framework and external communications services.

Successful operation may require:

- Active cellular service.
- Compatible SIM subscriptions.
- Android default SMS role ownership.
- Required Android permissions.
- Carrier MMS configuration.
- Mobile data for carrier MMS.
- Compatible IMAP and SMTP servers.
- Valid email credentials.
- Authorized OAuth configuration.
- Compatible independent IMS/RCS provider credentials.
- Compatible MSRP relay or peer.
- Available Android media decoders.
- Appropriate background execution permissions.

The following should not be interpreted as unconditional guarantees:

- Delivery of every carrier SMS or MMS.
- Universal RCS interoperability.
- Automatic carrier RCS activation.
- Compatibility with every iPhone audio format.
- Compatibility with every email provider.
- Successful playback of every recognized audio container.
- Exact scheduled transmission under all Android power-management conditions.
- Complete restoration of message history through settings backup.
- Complete protection of communication metadata through OpenPGP.
- Complete live RCS delivery/read receipt and typing-indicator functionality.

Physical-device testing remains necessary to establish compatibility with specific carriers, devices, audio codecs and email/RCS providers.

---

49. Source documentation

The supplied source archive includes technical documentation covering:

- Application implementation specifications.
- SMS/MMS transport.
- Email integration.
- Multi-account email.
- Composition workflows.
- Display profiles.
- OpenPGP security and keys.
- Account backup and restoration.
- Maclean Phone integration interfaces.
- RCS foundation and authentication.
- IMS registration.
- CPIM pager messaging.
- RCS session and file-transfer implementation.
- Original messaging functionality preservation.
- RCS dependency inventory.
- Security and licensing audits.
- Historical bug-report findings.
- Release compliance.
- Build verification.
- Third-party licensing notices.

Important files include:

- README.md
- CHANGELOG.md
- LICENSE
- LICENSE-NOTICE.md
- THIRD-PARTY-NOTICES.md
- RELEASE-COMPLIANCE-MATRIX.md
- SOURCE-AUDIT-REPORT.md
- BUILD-VERIFICATION-1.5.7.md
- docs/COMPOSE-WORKFLOWS.md
- docs/DISPLAY-STYLES.md
- docs/SECURITY-AND-KEYS.md
- docs/EMAIL-INTEGRATION-SPEC.md
- docs/MULTI-ACCOUNT-EMAIL-SPEC.md
- docs/RCS-1.5.4-IMPLEMENTATION-AND-VERIFICATION.md
- docs/RCS-1.5.4-SECURITY-AND-LICENSING-AUDIT.md
- docs/RCS-1.5.4-DEPENDENCY-INVENTORY.md
- docs/RCS-1.5.4-ORIGINAL-FUNCTIONALITY-PRESERVATION.md

Historical documentation describes earlier implementation stages. Current functionality should be interpreted using the latest source and applicable release verification documents.

---

50. Development philosophy

Maclean Messaging is designed around:

- Open-source communications.
- User control.
- Local data ownership.
- Optional encryption.
- Independent provider selection.
- Standalone cellular messaging.
- Minimal external dependencies.
- Configurable appearance.
- Efficient background processing.
- Compatibility with conventional communication systems.
- Transparent transport limitations.
- Freedom from mandatory advertising and analytics services.
- Preservation of existing messaging functionality during application development.

The objective is to provide a unified communications application without unnecessarily requiring proprietary messaging applications or mandatory developer-controlled infrastructure.

---

51. License and developer

Maclean Messaging is developed by Maclean Of Duart Enterprises Corp.

Distributed under the GNU Affero General Public License version 3.0.

Applicable third-party components retain their original licenses and copyright notices.

Users may study, modify, redistribute and contribute to the application in accordance with the applicable open-source licensing requirements.

Website:

https://macleanofduartenterprises.com

Application: Maclean Messaging

Release: 1.5.7

Version code: 10507

Platform: Android 10 and later, ARM64

Open-source. Customizable. Independent communications.
