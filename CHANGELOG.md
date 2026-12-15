# @topics-so/sdk

## 0.10.0

### Minor Changes

- 7273f76: `Asset` gains `description`: the scene a photo shows, read once after upload and reused by every slide drawn from it.
- f26fa48: `slides[].crop` on `topics.studioPosts.update` and `topics.series.items.update` moves a slide's photo inside the frame, or crops a new one given with `photoAssetId`.

## 0.9.0

### Minor Changes

- 6adc832: A creation now returns `assetId`, the library photo a still is drawn from, and `crop`, where that photo is cropped to the frame. A still's `url` changes with every edit, and takes `?w=240`, `?w=480` or `?w=1080` for a smaller copy.

## 0.8.0

### Minor Changes

- 0a3133a: `topics.studioPosts.update(id, { slides })` swaps a slide's photo for an image asset and rewrites its text layers on any post, drafts and one-offs included, the same way `topics.series.items.update` does for a series slot.

## 0.7.0

### Minor Changes

- 98f9695: `new Topics({ organizationId })` acts on another brand the key's user is on, with the scopes their role there allows. Use `topics.withOptions({ organizationId })` to switch brands from one client.

  `topics.series.items.update(seriesId, itemId, { slides })` changes a slide's photo (`photoAssetId`) and the words in its text layers (`text`), redrawing each slide before it returns. A manual series' `cadenceDays` takes `null` to plan no posts of its own.

## 0.6.0

### Minor Changes

- edabf9d: Accounts and posts can now have the platform `facebook`. A connected Facebook Page reports posts and metrics like the other platforms, and `topics.series.create`, `topics.series.update` and `topics.series.items.publish` can deliver to it.
- ea81ddc: `topics.series.items.getTiktokOptions(seriesId, itemId)` reads what a slot's TikTok account allows right now, `topics.series.items.postToTiktok(seriesId, itemId, body)` posts the slot there with the privacy, interactions and disclosure chosen for that post, and `topics.series.items.getTiktokStatus(seriesId, itemId)` follows it until it is live. A slot due on a TikTok series that posts directly now waits as `awaitingApproval` until it is posted this way.
- c625ec2: A series can now publish to a connected YouTube channel, uploading its reels as public Shorts. Series carry a new `youtubeMadeForKids` field, set through `topics.series.create` and `topics.series.update`, that tells YouTube the audience of every upload.

## 0.5.1

### Patch Changes

- Built with the latest tooling (tsdown 0.23.9). No changes to the API.

## 0.5.0

### Minor Changes

- c6b3119: A series now carries `pausedReason` and `pausedAt`. A series that runs out of credits or reaches its monthly budget pauses itself with `outOfCredits` or `budgetReached`, and resumes on its own once it can pay again.

  A post whose time passed while nothing could send it is now `missed`. `topics.studioPosts.list({ status: "needsYou" })` lists the posts that wait on a person, and `topics.studioPosts.schedule(id, body)` puts a failed or missed post back in the queue.

- c6b3119: `topics.studioPosts.create(body)` starts a draft post, on its own or in a series, and `topics.studioPosts.schedule(id, body)` puts it in the queue. `list`, `get`, `update`, `delete`, `unschedule`, and `duplicate` manage the rest.

### Patch Changes

- 96652f3: `for await` over a list result still walks every page in order; the iterator now delegates to the next page instead of looping in place.

## 0.4.0

### Minor Changes

- faa58c1: Draw posts with designs. `topics.designTemplates` lists, creates, updates, and deletes design templates: layered text, images, and shapes, with carousel templates for a cover, numbered beats, and an end slide. `topics.series.items.create` takes `slides` (a photo and text per slide), `templateId`, `caption`, and `hashtags`, and `topics.creations.rerenderOverlay` takes a `design`. Series take a `designTemplateId`, the brand kit takes `colors` and font assets, and assets accept kind `font`.

## 0.3.0

### Minor Changes

- b773dc6: `topics.posts.list()` leaves out posts deleted, archived, or made private on the platform; pass `includeRemoved: true` to bring them back. Every post now carries `removedAt`, and `topics.posts.get()` lists only the slides still on the post.

## 0.2.0

### Minor Changes

- c1ccd96: `topics.accounts.list()` returns the brand's connected accounts with their handle, profile picture, profile link and follower count.

## 0.1.2

### Patch Changes

- The source is public at [github.com/topics-so/sdk-typescript](https://github.com/topics-so/sdk-typescript), and releases are published from there with npm provenance.

## 0.1.1

### Patch Changes

- A fuller README: a method reference for every endpoint, generated from the spec, plus guides for errors, retries, timeouts, multiple brands, and Next.js. The OpenAPI spec is importable as `@topics-so/sdk/openapi.json`, and the package ships its MIT license.

## 0.1.0

### Minor Changes

- First release. `new Topics({ apiKey })` exposes every endpoint as a typed method (`topics.series.items.skip(seriesId, itemId)`), with typed errors per API error code, automatic retries that reuse one idempotency key, `for await` pagination, `.withResponse()` for headers and request ids, and helpers for generating images and videos, waiting on creations, and uploading assets.
