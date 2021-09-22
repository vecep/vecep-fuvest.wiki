### Summary 
As we currently rely on a [cloud storage service](https://cloudinary.com/) to keep our project's images saved, we need to synchronise its events with our database.

Every time you call our API, there's a `Service` on the Image module, which handles the responsibility of uploading/deleting/renaming assets on Cloudinary.

However, if you were to perform those actions straightly on Cloudinary Media Library page, we'd need to somehow execute the same operations on our database's registers.

And that's when **webhooks** come in handy.

### Configuring webhook endpoint on Cloudinary

In a whole, you just have to:

- Go to **Cloudinary**;
- Enter the **Settings > Upload > Notification URL** section;
- **Paste** our current API's endpoint which handles all webhooks;
- Save.

### Configuring webhooks on local development

In order to integrate with Cloudinary when using localhost servers only, do the following:

1. On the `server` folder of the project, make sure that the `ngrok` dependency is properly installed. If not, run:
```
  $ npm install ngrok --save-dev
```
2. Run the backend.
3. Run `ngrok`, pointing to the current **port** in use:
```
  $ ngrok http 3001
```
4. Copy the secure (https) **Forwarding link**.
5. Add the correct path to the end of the copied url: `/api/image/webhook`.
6. See [Configuring webhook endpoint on Cloudinary](#Configuring-webhook-endpoint-on-Cloudinary)