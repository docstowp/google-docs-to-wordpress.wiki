# How to Convert Google Docs to WordPress

This page explains how to convert Google Docs to WordPress using the **Docs to WP Pro** addon. 

Follow the steps below to convert Google Docs to WordPress

1. Install the [Docs to WP Pro](https://workspace.google.com/marketplace/app/docs_to_wp_pro/346830534164) add from the Google Workspace Marketplace

2. From the extensions menu, select **Docs to WP Pro** > **Push to WordPress**  

3. Click the **Push to WordPress** button

4. Google Docs content will be pushed to WordPress, including images 


## 1. How to Configure sites in Docs to WP pro

1. Click the `configure` option on the top left to open the configure window.

![Google Docs to WordPress configure window](https://github.com/docstowp/google-docs-to-wordpress/assets/150335407/554cd15b-4c36-4351-b8e4-d062cb9bb77c)

2. Enter the WordPress site details, the Site URL, username and the application password. Click *Add Site*.

3. If the site credentials are validated, the site will be added. If you wish you can configure the defaults for your site. 

![Configuring defaults for the Wordpress site](https://github.com/docstowp/google-docs-to-wordpress/assets/150335407/63e5aac4-390c-473d-b8cd-a4b15ae29ecf)

4. You can configure default values for the following properties.

   a. **Site Editor Type** - Possible values are *Classic editor* and *Gutenberg editor*. Select the editor type you use on your WordPress site. If your WordPress site has the Classic editor, the Google Docs content will be pushed as plain HTML. If your site has the Gutenberg editor, the Google Docs content will be pushed as Gutenberg blocks.

   b. **Default Publish Status** - Possible values are `Draft` and `Publish`. 

   Select `Draft` to publish the Docs content to your WordPress as draft posts, and later you want to publish from the WordPress dashboard. 
 
   Select `Publish` to publish the Docs Content to WordPress in a published status. With this option, you avoid manual work of publishing the post again from the WordPress dashboard. This is purely decided based on your workflow.

   c. **Default Post Type** - Possible values are *Post*, *Page*, and any other custom post types you've configured on your site. Select the default type of the post you want the Google Docs content to be pushed as. For example, choose *Post* to publish your Google Docs as a WordPress post. You can also change it to a different type in the publish window while publishing each post.

5. **Image Settings** - There are two image settings.

   a. **Use first image as featured image** - Enable this option to use the first image available in Google Docs as the featured image for your WordPress posts.

   b. **Compress large images** - Enable this option to compress the images before uploading them to your WordPress media library. Google Docs already compresses the images with the best suitable compression ratio. If your images are still larger in size, you can enable this option.

6. **Other Settings**

   a. **Enable Accessibility Checks** - Enable this option to check your content for accessibility before pushing it to WordPress. For example, missing titles, incorrect heading levels, and missing image alt texts. Even if this is not enabled, you can check the suggestions when you perform the SEO check independently before publishing. This option prevents publishing the post to WordPress when these checks are not passed.

   b. **SEO Plugin** - Select your SEO plugin used on your site: *RankMath* or *Yoast*. This will help update the *Focus Keyword* and *Meta Description* in WordPress, ensuring consistency in your data. If you later want to update the post from Google Docs, the focus keyword and meta description information are already available there.

7. **Default Categories and Tags** - Select the `Categories` and `Tags` the needs to be enabled by default for your posts. You can also select different categories, and tags in the publish window while publishing each post.  
 
Click `Save` to save the configuration. 

## 2. How to use the options available in the *Push to WordPress* window

<iframe src="https://docs.google.com/document/d/e/2PACX-1vQ0FocIRYTiKs206lRGyL-bQ-gdGuGBgGCC0k8GQ_VCHxwUH3nmFcsI7arZtZk_Hi1GUdhWBXeSwnCh/pub?embedded=true"></iframe>