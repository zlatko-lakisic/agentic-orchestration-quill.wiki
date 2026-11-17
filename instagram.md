# Instagram

![From a published post to an Instagram post: caption, 4:5 crop, and the bio link](images/instagram.jpg)

AO Quill can post every new article to Instagram, with a caption written for each language, and keeps one link in your bio that always leads to the newest post.

## Connecting

On the **Instagram** tab:

1. Create a Meta **Business** app and add the Instagram use case **Manage messaging & content on Instagram**, then open **API setup with Unified login**.
2. In that configuration, allow Instagram accounts and the permissions `instagram_basic` and `instagram_content_publish`. Add the redirect URL shown on the tab.
3. Enter the **Meta app ID** and **app secret** (App settings → Basic) and the **configuration ID** (`config_id` in Meta’s Login URL), then save. Press **Connect Instagram** and share **exactly one** professional Instagram account. Or paste an access token from Meta’s **Generate access tokens → Add account**.

While the app is in development mode, add the Instagram account under App roles as an Instagram tester and accept the invite in Instagram. The app secret and the token are never shown again.

## Captions

When Instagram is on, the run writes a caption and hashtags for each language that posts to Instagram, in the Publish step:

- a hook line,
- a short summary using only the article's facts,
- the call to action (*link in bio*: links in captions do not work),
- hashtags: the post's own, then your fixed ones, at most 30.

A caption that cannot be written never fails the run; WordPress then builds one from the title and excerpt.

## Posting

About a minute after a post goes live (at once in Publish mode, or when an editor publishes a post saved for review), WP-Cron posts it:

- only AO Quill posts, only in the chosen languages, once,
- the featured image cropped from the centre to 4:5 (or 1:1), 1080 px wide, JPEG,
- the Instagram link of the post is stored and shown in an **Instagram** column on the Posts list and a box in the post editor.

**Post again** on the tab posts it a second time.

## The bio link

Every site has `/ig-latest/` (the path can be changed). It redirects to that site's newest published AO Quill post, or to the home page when there is none:

| Link | Goes to |
|---|---|
| `example.com/ig-latest/` | The newest English post |
| `example.com/de/ig-latest/` | The newest German post |

Put it in your Instagram bio once. It works whether posting is on or not, and is never cached or indexed.

## Instagram generation tab

Pick any post (human or AO Quill, published or pending) and press:

- **Test run**: write the caption and make the cropped image, post nothing,
- **Generate and post**: the same, then post it (published posts only, Instagram connected).

One Instagram job runs at a time; it goes before a due post run, because it is one short AO call. The tab keeps the last 15 jobs.
