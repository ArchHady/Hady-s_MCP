# Hady's MCP - Privacy policy

Publisher: Hady. Contact: [architect.hady@gmail.com](mailto:architect.hady@gmail.com). Last updated: 27 December 2026.

## In short

Hady's MCP is an add-in for Autodesk Revit that lets an AI assistant you choose work in the model you have open.
It runs on your own computer. The publisher runs no server for it, receives none of your data, and collects no
usage statistics. There is no account to create, and your data is not sold.

The AI assistant you connect does receive information from your model. Which assistant that is, and what you ask it, is up to you.

## Information the add-in uses

| Information | Why | Where it is kept |
|---|---|---|
| Model information: elements, parameters, views, sheets, pictures of views, Revit's windows | To answer what you ask the assistant, and to make the changes you ask for | Given to the assistant you connected. Pictures of views are kept in `%Temp%\MCP\Captures`. |
| Log: time, tool name, result, duration, error messages | To find faults | `%AppData%\MCP\logs` |
| Settings, and your Anthropic API key if you enter one | To keep your choices. The key is needed only for the chat panel. | `%AppData%\MCP\settings.json`. The key is encrypted for your Windows user. |
| What you save or record: commands, workflows, recordings of steps, review comments, sandbox scenes | So you can use them again | `%AppData%\MCP` and `%LocalAppData%\MCP`. Comments go into the model only when you publish them. |
| Your Windows user name | To show who wrote a shared command, rated it or ran it | Only in the shared library folder, and only if you use it |
| The settings files of Claude Desktop and Claude Code | To add this add-in's connection to them, under the name "revit", when Revit starts | Where those apps keep them. You can turn this off. |

## What leaves your computer, and who receives it

- **The AI assistant you connect**, such as Claude Desktop or Claude Code, connects to the add-in on your own
  computer. It receives what its requests read from the model and may send that to its provider. The provider's
  terms and privacy policy apply.
- **The chat panel inside Revit** is optional and works only after you enter your own Anthropic API key, or one is
  set on your computer in `ANTHROPIC_API_KEY`. It sends your messages, and the model information needed to answer
  them, to Anthropic at `https://api.anthropic.com` over an encrypted connection. Anthropic's terms and
  [privacy policy](https://www.anthropic.com/legal/privacy) apply. The conversation is not saved by the add-in.
- **The shared library** is a folder that you or your organisation choose. What you publish there, your Windows
  user name, your ratings and how often you ran an item can be read by everybody who can open that folder.

The add-in makes no other connection to the internet.

## Does information leave your country?

- **By the add-in itself: no.** It keeps its files on your own computer and sends nothing to the publisher.
- **By the chat panel, if you use it: possibly yes.** Anthropic is a company in the United States. Your messages and the
  model information sent with them are stored there and,
  as Anthropic [explains](https://privacy.claude.com/en/articles/7996890-where-are-your-servers-located-do-you-host-your-models-on-eu-servers), may be processed in the United States, Europe, Asia and Australia. If you do not use the panel, nothing is sent this way.
- **By the AI assistant you connect: that depends on its provider.** Claude Desktop and Claude Code are also Anthropic's,
  so information they send can go to the United States and other countries too. For another assistant, read its
  provider's privacy policy.
- **By the shared library: only if the folder is in another country.** You or your organisation choose where it is.

If your model must not leave your country, do not enter an API key, and connect only an assistant whose provider
keeps the information where you need it.

## Protection

- The connection is open on your own computer only. Other computers cannot reach it, and requests from web sites are refused.
- Code written by an assistant runs only after you approve it in Revit.
- Exports to a folder other than `Documents\MCP` need your permission.

## How long it is kept, and how to delete it

- The files above stay on your computer until you delete them. Uninstalling the add-in does not remove them:
  delete `%AppData%\MCP`, `%LocalAppData%\MCP` and `%Temp%\MCP`.
- A command that you delete can be restored for 30 days.
- In a shared library, delete your files in its `items`, `ratings` and `runs` folders, or ask whoever manages the folder.
- For information that an AI provider has received, use that provider's own settings or contact it.

## Your choices

- **Stop the connection:** click MCP Stop on the BIM Tools tab. From then on no assistant can read the model.
- **Not be connected to Claude automatically:** set `registerWithClaude` to `false` in the settings file.
- **Not use the chat panel:** leave the API key empty.
- **Withdraw your agreement altogether:** uninstall the add-in and delete the folders above.

## Questions and changes

Write to [architect.hady@gmail.com](mailto:architect.hady@gmail.com). If you write, your message and address are
used only to answer you. When this policy changes, the new text is published here and has a new date at the top.
