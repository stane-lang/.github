# Contributing to Stane

You can help with a decision you know well, a confusing sentence, a diagram, a test or a change to the code. If a team would struggle to explain what an agent is allowed to do, we'd like to hear where the explanation breaks down.

Start with the README and contribution guidance in the repository you're working on. These are the shared defaults for projects in `stane-lang`.

## Bring a case from your work

Use invented details. A few lines in an issue can be enough for someone else to turn your example into a test.

| Question | Example |
| --- | --- |
| What did the agent propose? | Close a repair after an inspection. |
| What can we verify independently? | The repairs register still lists one outstanding visit. |
| What should happen? | Keep the repair open, even if a reviewer approved closure. |
| How would we know? | Check the record after the request and confirm that no closure was recorded. |
| What would change the answer? | The final visit is complete and the current request has the required approval. |

Tell us where your team would disagree with the outcome. That distinction can uncover a missing rule, an unclear guide or a useful test. You don't need to write Stane or Rust to contribute one.

## Make a change

1. Check existing issues for related work. A direct pull request is fine for a small correction. For a change to the language, permissions or compatibility, describe the problem first so others can help shape the solution.
2. Work from the current default branch. Keep each change focused and use a short commit message that explains the result.
3. Follow the checks described in that repository. Read rendered documentation and try any instructions you changed. For a rule, exercise both an allowed action and a refusal. If it writes somewhere, check the destination after a retry.
4. In the pull request, describe what changed, how you checked it and what remains untested. Flag any new permission, dependency or migration. If you used an agent, explain what you verified yourself.

Use material you have permission to share. Check the project's licence and identify the source and terms of any third-party work. Follow the community code of conduct and keep feedback specific to the work.

## Keep sensitive information out of public reports

Use disposable test environments. Leave out credentials, personal information, customer records, internal links and unredacted logs or screenshots.

If you find a way to bypass a control or expose protected information, follow the project's security policy and report it privately. If no private route is listed, ask a maintainer how to reach them privately without including details of the issue.
