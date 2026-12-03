# Update an Existing Project

Edit your project’s text and images, then submit a pull request (PR) for review.

**Watch:** [Download video — 8:21, silent](https://github.com/Interactive-Realities-Lab/lab/releases/download/website-tutorial-2026-12/Update_Your_Project.mp4). Follow the numbered steps below. Copy code from this README.

Have your GitHub account, project text and image ready. The example is **AR Navigation and Wayfinding**; use your own account and project files.

## Steps

| Step | Video | What to do |
| --- | --- | --- |
| **1. Open your copy** | 00:12 | Open [the lab repository](https://github.com/Interactive-Realities-Lab/lab) and sign in. First time: **Fork → choose your account → Create fork**. Already have a fork: **your profile → Repositories → lab**. Confirm **your username / lab** at the top. |
| **2. Sync main** | 00:37 | In your copy, select **main → Sync fork → Update branch**. If already up to date, continue. |
| **3. Create a branch** | 00:52 | Open the **main** dropdown, type `update-your-project`, then choose **Create branch … from main**. Use this branch for every edit and upload below. The video uses `update-ar-navigation`. |
| **4. Update the text** | 01:29 | Open **content → projects → your .md file → pencil**. Replace the paragraph below **Members**. To save: **Commit changes… → enter a short message → Commit directly to your update branch → Commit changes**. |
| **5. Open the image folder** | 02:22 | Click **lab beside content in the file path**. Check your branch. Open **assets → media → projects → your project folder**. Folder missing? Follow **Step 5A** below. Otherwise, continue to Step 6. |
| **6. Upload an image** | 04:06 | Inside the folder: **Add file → Upload files → choose your files**. Wait for the upload. Enter a message, select **Commit directly to your update branch**, then **Commit changes**. Confirm the image appears. |
| **7. Copy its path** | 04:29 | Open the image. Click the **copy icon beside its file path**. Remove only the leading `assets/`. Use this path in Steps 8 and 9. |
| **8. Add the page image** | 05:01 | Click **lab in the file path → content → projects → your .md file → pencil**. Paste the **Page image** code below the introduction. Fill in the path, description and caption. |
| **9. Set the Research thumbnail** | 05:31 | In the same file, add the **Research thumbnail** code below between the two `---` lines at the top. If these fields exist, update them. Keep field names at the left margin. |
| **10. Save the page** | 06:02 | Check the path and code. **Commit changes… → enter a message → Commit directly to your update branch → Commit changes**. |
| **11. Compare branches** | 06:33 | Click **Pull requests → New pull request**. Choose the four settings in **Step 11A** below. Click **compare across forks** if the repository selectors are hidden. |
| **12. Submit the PR** | 07:17 | Review the changed files → **Create pull request**. Enter a title and short description. Keep **Allow edits by maintainers** checked. Click **Create pull request** again. An **Open** PR with a number confirms submission. Open **Checks**, then wait for review. |

**Returned to main?** Use the branch dropdown above the files to select your update branch. Your saved changes are still there. To navigate, use **lab in the file path**, rather than the repository name at the very top.

**Keep Members links and other page settings unchanged.** Edit `summary` only to update the short description on the Research card.

## Step 5A — Create a missing image folder

Video: **02:48**. Skip this section if your project's image folder already exists.

| Order | Action | What you should see |
| --- | --- | --- |
| 1 | On your update branch, open **assets → media → projects**. | Existing project folders. |
| 2 | Click **Add file → Create new file**. | A filename field and an empty file editor. |
| 3 | In the **filename field**, type `your-project-folder/.gitkeep`. | The folder name moves into the path; `.gitkeep` remains in the field. |
| 4 | Leave the **file body empty**. Click **Commit changes…** at the top right. | A save dialog. |
| 5 | Enter `Create image folder`. Select **Commit directly to your update branch → Commit changes**. | The saved file or folder. |
| 6 | Open the folder and check your branch. | `.gitkeep` is listed. Continue to Step 6; upload the image beside it. |

Example filename to enter from `assets/media/projects`:

```text
ar-navigation-wayfinding/.gitkeep
```

Use your own folder name. **Keep the dot in `.gitkeep`; do not add `.txt`.** Leave the file empty. If already inside the folder, type only `.gitkeep` to avoid creating a second folder.

## Step 11A — Select the PR destination

| Selector | Choose |
| --- | --- |
| **base repository** | `Interactive-Realities-Lab/lab` |
| **base** | `main` |
| **head repository** | Your own `USERNAME/lab` |
| **compare** | Your update branch, such as `update-ar-navigation` |

No “Compare & pull request” banner? **Pull requests → New pull request** works without it. Leave other lab branches unchanged.

## Copyable code

### Page image

Paste below the introduction. Replace `IMAGE_PATH`, the description and caption. Keep the rest unchanged, especially `src` and both `project_figure` tags.

```text
{{< project_figure src="IMAGE_PATH"
    alt="Describe the image."
    max_width="820" hover="true" >}}
Your image caption.
{{< /project_figure >}}
```

Copy the file path, not the browser URL. The recorded example uses:

```text
assets/media/projects/ar-navigation-wayfinding/ar-navigation-wayfinding/floor-trail.png
```

Remove only `assets/`:

```text
media/projects/ar-navigation-wayfinding/ar-navigation-wayfinding/floor-trail.png
```

The repeated folder is specific to this recording. Use your file’s actual path and capitalization; do not add another folder to match the example.

### Research thumbnail

Place between the two `---` lines at the top. Use the same image path and a short description.

```yaml
project_image: IMAGE_PATH
image_alt: Describe the image.
show_project_hero: false
```

This sets the Research card image separately. `show_project_hero: false` prevents a duplicate image above the introduction.

### Optional YouTube video

Paste into the page body. Replace `VIDEO_ID` with the ID after `v=` or `youtu.be/` in the YouTube link, and replace the title.

```text
{{< youtube id="VIDEO_ID" title="Project video" loading="lazy" >}}
```

Use an approved public or unlisted video that allows embedding. No video? Skip this block. Do not upload the video file to the repository.

## If something goes wrong

- If **There isn't anything to compare** appears, select your update branch on the right; keep the lab's base branch on `main`.
- Cannot find **Files changed** or **Checks**? Open the numbered PR; these tabs are below its title.
- A check failed? Open **Checks → failed build → failed step/log**. Fix the file on the **same branch** and commit; the PR updates automatically. If unsure, ask the maintainer. Do not merge or create another PR.
- Code appears as text in GitHub Preview? This is normal for the image and video blocks; the website renders them after building.
- Image visible on the project page but missing from Research? Check the thumbnail fields in Step 9.

The maintainer reviews and merges your PR. Once deployment succeeds in **Actions**, check the Research card and project page. Next time, sync `main` and create a new branch.

New profiles and News posts use separate instructions.
