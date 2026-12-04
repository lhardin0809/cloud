# Project 1: Host a static website on AWS

In this project you put a small website online using **Amazon S3**, AWS's file storage service.
No servers, no code to deploy, just files in a bucket that the internet can read.

By the end you will have a public web address that shows your own page, and you will know how to
delete everything so nothing keeps charging you.

**Time:** about 30 to 45 minutes.
**Cost:** should be free or a few cents for a tiny site like this. See [Cost and the Free Tier](#cost-and-the-free-tier).

## What's in this folder

```
static-website/
├── README.md        this guide
└── site/
    ├── index.html   the home page
    ├── error.html   the page shown when a file isn't found
    └── styles.css   colors and layout
```

You upload the three files inside `site/`. Not this guide.

## What you'll learn

- What an S3 **bucket** and an **object** are
- How **static website hosting** works in S3
- What **public access** and a **bucket policy** do
- How to clean up AWS resources when you're done

---

## Step 0: Preview the site on your computer

1. Download or clone this repo.
2. Open the `static-website/site` folder.
3. Double click `index.html`. It opens in your browser.

Want to make it yours? Open `index.html` in any text editor (Notepad works, VS Code is nicer),
change the words, save, and refresh the browser.

## Step 1: Get ready in AWS

1. Sign in to the [AWS console](https://console.aws.amazon.com/).
   If you don't have an account yet, creating one asks for a payment card, even for free use.
2. **Set a budget alert first.** This emails you if anything starts costing money.
   - In the search bar at the top, type **Budgets** and open it.
   - Choose **Create budget**, then the **Zero spend budget** template.
   - Enter your email and create it.
3. Pick a **region** in the top right corner, for example **US East (N. Virginia) us-east-1**.
   Use the same region for every step.

## Step 2: Create a bucket

A bucket is a container for files. Its name must be unique across all of AWS.

1. Search for **S3** and open it.
2. Choose **Create bucket**.
3. **Bucket name:** something like `logan-cloud-site-2026`. Lowercase letters, numbers and dashes only.
4. Scroll to **Block Public Access settings for this bucket**.
   - **Uncheck** "Block all public access".
   - Tick the box that says you acknowledge the bucket may become public.
   - This is needed because a website has to be readable by anyone.
5. Leave everything else as it is and choose **Create bucket**.

> Only ever put website files in this bucket. Anything in it can be read by anyone on the internet.

## Step 3: Upload the website files

1. Click your bucket's name to open it.
2. Choose **Upload**, then **Add files**.
3. Select `index.html`, `error.html` and `styles.css` from the `site` folder.
4. Choose **Upload**, then **Close**.

The files must sit at the top level of the bucket, not inside a `site/` folder.

## Step 4: Turn on static website hosting

1. In your bucket, open the **Properties** tab.
2. Scroll to the bottom to **Static website hosting** and choose **Edit**.
3. Choose **Enable**.
4. **Hosting type:** Host a static website.
5. **Index document:** `index.html`
6. **Error document:** `error.html`
7. Choose **Save changes**.
8. Scroll back down to **Static website hosting**. You'll now see a **Bucket website endpoint**.
   It looks like `http://logan-cloud-site-2026.s3-website-us-east-1.amazonaws.com`. Copy it.

If you open that address now, you'll get **403 Forbidden**. That's expected. Step 5 fixes it.

## Step 5: Let the public read the files

A **bucket policy** is a small set of rules written in JSON. This one says
"anyone may read (GetObject) any file in this bucket", and nothing else.

1. Open the **Permissions** tab.
2. Under **Bucket policy**, choose **Edit**.
3. Paste this, and replace `YOUR-BUCKET-NAME` with your real bucket name:

   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Sid": "PublicReadForWebsite",
         "Effect": "Allow",
         "Principal": "*",
         "Action": "s3:GetObject",
         "Resource": "arn:aws:s3:::YOUR-BUCKET-NAME/*"
       }
     ]
   }
   ```

4. Choose **Save changes**.

## Step 6: Visit your website

Open the **Bucket website endpoint** you copied in Step 4. Your page should load.

Try adding `/nothing-here` to the end of the address. You should see your error page.

### If something goes wrong

| What you see | Most likely cause |
| --- | --- |
| 403 Forbidden | The bucket policy is missing, the bucket name in it is wrong, or Block Public Access is still on. |
| 404 Not Found | The files are inside a folder in the bucket, or the index document name isn't exactly `index.html`. |
| Page loads with no colors | `styles.css` wasn't uploaded, or it's in a different folder from `index.html`. |
| "Access Denied" XML page | You opened the object URL instead of the **website endpoint**. Use the address from Step 4. |

## Step 7 (optional): Add HTTPS with CloudFront

The S3 website address only works over `http://`. **CloudFront** is AWS's content delivery network.
It puts copies of your site close to visitors and gives you an `https://` address.

1. Search for **CloudFront** and choose **Create distribution**.
2. For the **origin**, paste your bucket's **website endpoint** (without `http://`),
   not the bucket name from the dropdown. If it suggests "use website endpoint", accept it.
3. Set **Viewer protocol policy** to **Redirect HTTP to HTTPS**.
4. If asked about a Web Application Firewall (WAF), choose **Do not enable security protections**
   for this practice site, since WAF costs extra.
5. Create the distribution and wait a few minutes until it's deployed.
6. Open the **Distribution domain name**, like `https://d1234abcd.cloudfront.net`.

Skip this step if you just want to see it work. It's a nice next step once Step 6 is done.

## Updating the site later

Change the files on your computer, then upload them again to the bucket with the same names.
They replace the old ones. If you set up CloudFront, it may show the old version for a while.

---

## Cost and the Free Tier

AWS offers a **Free Tier** for new accounts. What it includes depends on when your account was
created, so check the **Free Tier** page in the Billing console to see what you have.

For a site this small, S3 storage and traffic are tiny, usually zero or a few cents a month.
The zero spend budget from Step 1 will email you if anything is charged.

Things that **do** cost money and that this project avoids:
- Leaving lots of large files in S3
- CloudFront WAF protections
- Buying a custom domain name in Route 53

## Clean up: delete everything when you're done

Do this when you no longer want the site online, so nothing keeps charging you.

1. **CloudFront (only if you did Step 7)**
   - Open CloudFront, select your distribution, choose **Disable**, and wait until it finishes.
   - Select it again and choose **Delete**.
2. **Empty the bucket**
   - Open S3, select your bucket, choose **Empty**, type `permanently delete`, and confirm.
3. **Delete the bucket**
   - Select the bucket, choose **Delete**, type the bucket name, and confirm.
4. **Keep your budget alert.** It's free and useful for every future project.

Check the **Billing** dashboard a day or two later to make sure nothing new shows up.

## Ideas for what's next

- Change the page into a real portfolio for your cloud projects.
- Do the same steps with the **AWS CLI** instead of the console.
- Point a custom domain at it with **Route 53**.
- Make the bucket private and let CloudFront read it with **Origin Access Control**.
