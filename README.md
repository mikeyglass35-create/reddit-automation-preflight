# Reddit Automation Preflight

![A pair of paper review cards with an orange tab on a dark desk](reddit-preflight-cover.jpg)

**Review a Reddit draft against one community’s requirements before submitting it.** This free, local tool from SMTasker turns the rules you’ve checked into a short Markdown handoff. Use it for text posts, link posts, and comments.

[Try the tool](#try-the-fictional-example) · [Review a draft](#review-a-real-draft) · [Get the Markdown checklist](review-template.md) · [Explore SMTasker’s Reddit features](https://smtasker.com/reddit-automation/)

Use the checklist when a team has a draft ready but still needs to confirm where it belongs. Give the next reviewer the source they should reopen, the decisions already recorded, and anything that still needs a check.

## Try the fictional example

1. Select **Code → Download ZIP** on GitHub and extract the folder.
2. Open `preflight.html` in a browser and select **Load fictional example**.
3. Run **Review draft**. The result is **Needs review** because the reviewer marked flair as required and left it blank. Try entering `Experiment` in **Proposed flair** and running the review again to see the status change. That flair is for the fictional exercise. Use the actual community’s options for a real draft.
4. Select **Download Markdown** to save the checklist, source link, reviewer notes, and draft together. [See the exported example](example-review.md).

![Reddit Preflight showing the fictional example marked Needs review because its required flair is missing](example-preflight.jpg)

## Review a real draft

### Start with the community

Open the subreddit’s rules and any guidance linked from its sidebar or pinned threads. In **Community rules or guidance URL**, paste the Reddit page you consulted. In **Reviewer notes**, record the rule that affects your draft and any special destination, such as a weekly help thread. The checker matches the URL’s subreddit to your entry. You confirm what the rules say and whether the draft fits. [Reddit’s guide to rules](https://support.reddithelp.com/hc/en-us/articles/360043503951-What-are-Reddit-s-rules)

Community settings can restrict post formats and require flair. Check the composer for the options available to your account. If it shows a guidance message, read it before handing off the draft. [Community settings](https://support.reddithelp.com/hc/en-us/articles/15484546290068-Community-settings) · [Post flair](https://support.reddithelp.com/hc/en-us/articles/15484545678996-Post-Flair)

### Choose the contribution type

![Three formats and their required draft fields. Text post needs a title and body. Link post needs a title and destination URL. Comment needs body text and a parent thread URL.](reddit-draft-formats.png)

- **Text post.** Use a title that states what readers will learn or discuss. In the basil-cutting example, the body names what changed, what was observed, and one limitation. Record the flair requirement after checking the community.
- **Link post.** Enter the title and full destination URL. Open the destination yourself and check that it delivers what the title promises. If you have an affiliation, review the community’s policy and record the actual disclosure, such as “I wrote the observation log.” Select **Disclosure appears in the draft text** and enter the exact sentence. The tool looks for that wording in the body.
- **Comment.** Paste the full URL of the parent thread and answer the question raised there. In the fictional example below, the selected subreddit is `r/ExamplePlantLab`, but the thread URL points to `r/ExampleToolBench`. The checker flags the mismatch even though the URL has the shape of a valid Reddit thread.

![Actual preflight result for a fictional comment. The selected community is r/ExamplePlantLab and the parent thread is in r/ExampleToolBench. The result flags the mismatched thread.](reddit-comment-thread-review.jpg)

For a comment, paste a full URL that includes `/r/<community>/comments/<id>/`. The source and thread must use HTTPS on `reddit.com`, `www.reddit.com`, or `old.reddit.com`. A Reddit share link or domain alias may need to be opened first so you can copy the full URL.

### Resolve review flags

| What the review flags | What to check next |
| --- | --- |
| Rules unconfirmed or source mismatch | Reopen the rules for the destination and confirm that the recorded source belongs to it. Changing the subreddit resets both the rules and fit confirmations. |
| Unconfirmed or missing post flair | Check the current flair choices and record whether a flair is required. If it is, enter the chosen label. The checker checks that you entered a value. The Reddit composer shows which labels you can use. |
| Missing disclosure wording | Paste the exact wording as it appears in the draft body. If the community disallows that contribution, keep the draft in review and follow its submission rules. |
| Report out of date | Re-run **Review draft** after editing. The download button re-enables when the report reflects the current inputs. |

## Hand off the draft

Download the Markdown report and give the reviewer the draft, community source, and open items together. If you track work in a shared notes file, copy the [Reddit post checklist](review-template.md). Add who should resolve the remaining question and what they should reopen.

> **Fictional handoff example.** The writer recorded the rules for `r/ExamplePlantLab`. The reviewer should reopen the composer, check whether experiment notes need a flair, and confirm the wording under the chosen label before submitting.

**Needs review** means at least one check is unresolved. **Checks recorded** means the required fields and reviewer confirmations are present. Use the saved report as a record of what you checked, then confirm the live rules and composer before submitting manually. [Reddit’s guide to Post Check and eligibility](https://support.reddithelp.com/hc/en-us/articles/35317229808660-Post-Check-Poster-Eligibility-Guide)

## Run it locally

Open the downloaded `preflight.html` in a browser. The draft stays in the tab until you close or reload it. Save the Markdown file to keep a copy. The tool uses the fields and confirmations you enter and works offline without an account or API key. Link checks verify URL structure and the community name. Open the destination yourself to verify the page and its availability.

## Explore Reddit workflows in SMTasker

SMTasker’s Reddit features page covers supported interactions on connected Android devices, along with activity limits, active hours, and logs. Review those capabilities if you also manage Reddit account activity.

[Explore SMTasker’s Reddit automation features](https://smtasker.com/reddit-automation/)
