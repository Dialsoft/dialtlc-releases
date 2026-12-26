# Release notes: DIALTLC Major Chat

> Major Chat: a DDial-style chat room with 65,535 channels, handles in color and key-by-key private chat

By Marc (Dialsoft) and Claude (Anthropic AI). Original Major_Chat (1995) by DCP, Inc.

## v2.0.3 (2026-12-26)

First version for The Major BBS v10. Written new from the source of
Major_Chat 1.0.4 beta (DCP, Inc., 1995), with its commands and its look.

- Everything the beta could do: channels 1 to 65535, handles in color,
  private messages (/P5, or just /5), private chat key by key (/C5, /EX),
  pages (/TELL), actions (// laughs), moderated channels (/MOD, /N, /NX, /G,
  /PUBLIC, /PRIVATE), lineout, line spacing and ^ line breaks, /K for staff.
- Finished: commands the beta only listed. /SM shows the member list, /S123
  the profile for an account number, /X5 ignores somebody's private messages.
  /ACCT (staff) gives out the account numbers.
- Not included: the message base, e-mail and system message commands (/B, /E,
  /M) that the beta listed but never had. The BBS has its own.
- Settings can be changed inside the chat: /SET 1 and /SET 2.
- Lineout sends a caller back to the menu, and no longer ends the call. The
  option LINEACT brings that back, or switches lineout off.
- Limits that the beta had as options without effect now work: channel
  switches in 15 seconds, and the highest channel for limited callers.
- Colors are typed as |01 to |23. Callers can no longer send other screen
  codes to each other. A handle can't be the name of another user.
- Channel names and keys of the original's home board were replaced by
  neutral ones. Change them with /SET 2.
- Members of the 32-bit Major Chat of January 2026 are taken over.
- No activation code and no trial period.
- Tried on a real v10 board. That run led to these fixes since 2.0.1 and
  2.0.2, which were never published:
  - /SM lists every member, and /SW, /SM and /ACCT find a User-ID however it
    is typed.
  - "/P 5 hello", with a space, reaches line 5 like "/P5 hello". "/P Alice
    hello" still is the BBS's own paging command.
  - /? always shows the help of Major Chat, also when another module has a /?
    of its own.
  - The numbers on the settings screen line up.
