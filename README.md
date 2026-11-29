# issue-images

Public image host for screenshots linked from issues in private repos.

**This repo is public.** Anyone can see every file here, and deleted files stay in the git history. Before uploading, check the screenshot for email addresses, names, phone numbers, tokens, magic links, 2FA codes or QR codes, and customer data. Crop or blur them first.

## Layout

`<repo>/<issue-number>/<short-name>.png`, for example `cake-art-by-tuyen/45/sign-in-500.png`.

## Upload from the command line

```sh
gh api --method PUT repos/tieryn/issue-images/contents/<path> \
  -f message="Add <path>" -f content="$(base64 -w0 < screenshot.png)"
```

Then link it in the issue:

```markdown
![sign-in 500](https://raw.githubusercontent.com/tieryn/issue-images/main/<path>)
```
