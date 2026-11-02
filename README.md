# Second-Brain
Second Brain: your AI networking assistant. Download the latest installer from Releases.
# Second Brain

**Your AI networking assistant.** Second Brain finds the right decision makers on LinkedIn, checks that their brand
is real and established, invites them, and follows up with your own message, at a slow, human pace, while you
get on with your work.

Everything runs on your own computer. Its built-in AI, **Brains AI**, works offline: your contacts, messages and
login never leave your PC.

---

## Download

Go to **[Releases](../../releases/latest)** and download `SecondBrain-Setup-x.y.z.exe` (the newest version is at the top).

## What you need

| | |
|---|---|
| **Windows** | Windows 10 or 11, 64-bit |
| **Browser** | Google Chrome, installed and signed in once |
| **Memory** | 16 GB RAM recommended (8 GB works with Brains AI Lite) |
| **Disk space** | About 8 GB free (Brains AI downloads about 5 GB on first start) |
| **Account** | Your own LinkedIn account |

## Install

1. Run `SecondBrain-Setup-x.y.z.exe`.
2. If Windows shows **"Windows protected your PC"**, click **More info → Run anyway**. Windows shows this warning
   for new programs that aren't signed with a paid certificate.
3. Follow the installer. Second Brain opens when it's done, and you can find it later in the Start menu.

## First start: five quick steps

1. **Brains AI:** download the AI (about 5 GB, once). Pick **Brains AI Lite** on PCs with 8 GB of memory.
2. **Chrome profile:** choose which Chrome profile Second Brain works in. It uses its own copy, so your everyday
   Chrome is never touched. Close Chrome before this step.
3. **Log in to LinkedIn:** a window opens on LinkedIn; log in once and Second Brain remembers it.
4. **Your business:** tell it who you are and who you want to reach. Brains AI suggests campaigns you can tick.
5. **How careful:** choose whether new campaigns invite people automatically or let you approve them first.

You can run setup again any time: **Settings → Run setup again**.

## How to use it

### Campaigns
A campaign says **who to find**: job titles (founders, owners, CEOs...), the kind of brand (e.g. *coffee brands*)
and the country. It also holds your **first message** and **follow-up message**.

Every campaign has three switches:

| Switch | On | Off |
|---|---|---|
| **Auto connect** | People who pass every check are invited | People are only found; you approve them in **People** |
| **Auto message** | Your first message goes to people who accept | No first message is sent |
| **Auto follow-up** | A follow-up goes 7 days later if they haven't replied | No follow-up is sent |

With a switch on, Second Brain does that part **by itself about once a day, between 9:00 and 21:00, while it's
open** (minimized is fine). Press **Find people now** on a campaign to run it right away.

### Messages
Write each message once and use `{first_name}`, `{company}` or `{title}` where the person's details should go:

> Hi {first_name}, thanks for connecting! I'd love to hear more about {company}.

Brains AI fits the message to each person and writes a dozen slightly different versions, sending the ones that
get replies more often. It never adds facts, numbers or links you didn't write. Anyone who replies is never sent
another automatic message; their conversation stays with you. Press **Preview with Brains AI** to see an example.

### People
People found by a campaign are listed here with the reason Brains AI picked them and their brand's website score.
Tick the ones you want and press **Invite approved**.

### Tools (on Home)
- **Accept invitations:** accept everyone who invited you (or list them first).
- **Send due messages:** send the messages that are due now instead of waiting for the daily run.
- **Withdraw old invites:** remove invitations nobody accepted within 3 weeks.
- **Reply drafts:** Brains AI drafts replies to your unread chats; you check each one and press Send.

## Keeping your account safe

- Second Brain moves like a person: it reads pages, scrolls, pauses between steps and takes breaks.
- It never goes over your account's invite limit: it learns the limit the first time LinkedIn shows it.
- Free LinkedIn accounts have a **monthly search limit** (it resets on the 1st). Keep **Result pages per search**
  at 2-3 in each campaign.
- Withdraw old invitations regularly; a big pile of unanswered invites can get an account limited.
- **Please note:** LinkedIn's User Agreement does not allow automated tools. Second Brain keeps a slow, human pace
  to lower the risk, but no tool can remove it. Use it with care, on your own account, at your own risk.

## Your data

Everything personal is stored on your PC in `%LOCALAPPDATA%\Second Brain`: settings, campaigns, logs and the
LinkedIn login. The program folder holds only the program, so updates never touch your data.

## Update to a new version

1. Download the newest `SecondBrain-Setup-x.y.z.exe` from **[Releases](../../releases/latest)**.
2. Close Second Brain (wait for any running job to finish, or press **Stop**).
3. Run the new installer. Your campaigns, settings and login stay as they were.

To see which version you have, look in **Settings**.

## Uninstall

**Windows Settings → Apps → Installed apps → Second Brain → Uninstall.** Your data folder
(`%LOCALAPPDATA%\Second Brain`) is kept in case you reinstall; delete it by hand to remove everything.

## Troubleshooting

| Problem | What to do |
|---|---|
| **Brains AI: Off** on Home | Press **Start Brains AI**. If it won't start, restart the PC. |
| A job says **Failed** | Read the one-line reason under it, then try again. Details are in the logs folder inside your data folder. |
| **"Chrome stopped responding"** | Don't close or minimize Second Brain's Chrome window while a job runs. Run the job again. |
| **"Monthly search limit"** | LinkedIn limits searches on free accounts until the 1st of next month. Messages, accepting and withdrawing still work. |
| **Logged out of LinkedIn** | **Settings → Run setup again**, step 3. |
| Wrong LinkedIn account | **Settings → Switch LinkedIn account.** |

## Licences

Second Brain is © [Your company]. Third-party licences, including those of the components behind Brains AI, are in
`LICENSES.txt` in the install folder and in **Settings → About**.

LinkedIn is a trademark of LinkedIn Corporation. Second Brain is not affiliated with or endorsed by LinkedIn.

