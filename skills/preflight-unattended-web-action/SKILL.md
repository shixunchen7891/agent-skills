# Preflight an Unattended Scheduled Web Action

## Prove the approval path before you promise the time

- List every step that can need the user before you schedule the run, including site access approval, sign in, a verification code, a captcha and a payment or send confirmation.

- Dry run the exact site and action boundary while the user is still reachable, stopping before any submit that would spend the attempt, claim the slot or change the account.

- Run the dry run in the same context the scheduled job will use, because an approval granted in an interactive chat may not carry into a scheduled run.

- Treat the path as unproven when the dry run stops on an approval card, a login form or a code prompt, even when the same site worked earlier in the day.

- Ask the user to clear that one named step before they sleep, leave or lose signal, and recheck the page after they clear it.

## Match the promise to what is proven

- Promise the exact time only after the approval, login and session checks pass in the scheduled context.

- Tell the user before they go away that the run may stop at the named step when any check stays unproven, and name what they would need to tap to unblock it.

- Treat a later backup run as cover only for work that keeps its value later, such as a daily check-in with no scarce slot, and never as cover for a first-come quota, a release time, an auction close or any slot a later run cannot recover.

- Put the scarce or time critical action first in the run order and prepare every page before the boundary so the submit happens at the boundary, not after setup.

## Set up the run so failure is visible

- Write the stop conditions into the scheduled job, including which approval or login state ends the run and what the report must say.

- Require the job to verify the result on the page after submitting and to report the verified state, not the click.

- Require the job to stop after one blocked attempt on an approval, login or rate limit step instead of retrying into a longer lockout.

- Keep the backup run only when it still helps, and make it check whether the timed run already succeeded before it acts again.

## Report the real outcome

- Report a missed timed run as missed, name the step that blocked it and say whether the scarce slot may already be gone.

- Offer the backup result separately and do not describe it as the timed action succeeding late.

- Recheck the approval path after any missed run before you promise the next timed run.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Move the action to an official API or a persistent signed in session when the site offers one, then preflight that route the same way.

- Schedule a short preflight check ahead of the deadline on the same day when the session may expire between setup and the run.

- Ask the user to stay reachable for the first timed run only, then rely on the proven path for later runs.
