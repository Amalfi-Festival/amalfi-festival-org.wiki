Images used on the site need to have a few characteristics:

1.. **They need to be an appropriate file size.** The largest image files served on this website should be no more than 500 kilobytes (KB), and most of them have even smaller limits. Professional headshots can get up to several megabytes (MB). This is a problem especially for users on spotty WiFi networks or on limited data plans on their phones. Users expect web pages to load quickly, and including images with large file size can contribute to slow load times, especially if there are many of them on a page. (An example on this website is whenever you are showing a list of faculty, or a visual portfolio.)

2. **They need to have appropriate pixel dimensions.** Images that come from a digital camera, or professional headshots, often have really large pixel dimensions (~ 3000 x 2000 pixels). While this is appropriate for print, this is way more than is needed for display on a phone or laptop.

Every image that is included the site must be checked for these.

# Quick Guide

|Item|Location|Recommended dimensions|Recommended file size|
|-|-|-|:-:|
|Headshot of a person|```assets/people/[person-slug]/-headshot.jpg```|If height is longer: 1000px<br/>If width is longer: 750px|300KB max|
|Thumbnail of person's headshot|```assets/people/[person-slug]/-thumbnail.jpg```|300px x 300px|40KB max|
|Folder for images of faculty's visual portfolio|```assets/people/[person-slug]/```|For each image: 2000px max for width or height|500KB max|

Online tool to resize images: https://redketchup.io/image-resizer

# Help me!

## How do I check if the image is appropriate for use on the website?

Make sure the image's pixel dimensions and file size are appropriate.

### Check file size

1. There are many ways to check the file size. Below are two options.

    1. On Mac, use **Finder**.

        <img width="175" alt="Screenshot 2023-07-20 at 9 34 27 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/9fb14f8a-863b-4684-86ab-e5c208943037">

        *. *Select the image file* in Finder. The size is listed:

            <img width="947" alt="Screenshot 2023-07-20 at 9 37 06 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/611c3f34-e613-4c70-93f8-b5797d099d20">
            <img width="947" alt="Screenshot 2023-07-20 at 9 37 46 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/df11e7b2-7ba6-4c01-821b-8b7fc9c87c91">

    1. Load it into a **website** that can show you that info. I recommend [RedKetchup](https://redketchup.io/image-resizer), which also happens to be the tool we'll use to resize images.

        <img width="1036" alt="Screenshot 2023-07-20 at 10 16 19 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/be489b6d-867f-4e5c-bac1-648a1878efbe">

1. *Compare* that size with the table listed above.

    * If the image is a headshot, it should be no larger than 300 KB.
    * If the image is for a faculty's visual portfolio, it should be no larger than 500 KB.

1. If the file size is too large, [resize it]().

### Check pixel dimensions

1. There are many ways to check pixel dimensions. Below are three options:

    1. On Mac, **Finder** will sometimes show the pixel dimensions:

        <img width="715" alt="Screenshot 2023-07-20 at 10 04 41 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/43efa21d-7a6d-4a77-b259-263a413bae2f">

    1. If it is not listed there, you can open it in **Preview**.

        <img width="121" alt="Screenshot 2023-07-20 at 10 05 25 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/9498c86a-01fb-48d9-a565-cf3a23dd9978">

        * Select the menu item or click the (i) icon in the toolbar to show the info pane:

            <img width="924" alt="Screenshot 2023-07-20 at 10 06 45 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/c9c4de12-60a5-400b-b43a-14d06c2d4191">

    1. Another option is to load it into a **website** that can show you that info. I recommend [RedKetchup](https://redketchup.io/image-resizer), which also happens to be the tool we'll use to resize images.

        <img width="1036" alt="Screenshot 2023-07-20 at 10 16 19 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/be489b6d-867f-4e5c-bac1-648a1878efbe">

1. *Compare* that size with the table listed above.

    * If the image is a headshot, determine whether the width or the height has the larger pixel dimension. If the height is larger, it should be no larger than 1000 pixels. If the width is longer, it should be no larger than 750 pixels.
    * If you are creating a thumbnail from a headshot, the headshot image is very likely larger than 300 x 300. If it isn't, consider asking the person for a higher-quality headshot.
    * If the image is for a faculty's visual portfolio, neither width nor height should be larger than 2000 pixels.

1. If the pixel dimensions are too large, [resize it](). If you are creating a thumbnail from a headshot, follow the same steps.

## How do I resize an image, or create a thumbnail from a headshot?

If you are familiar with Preview on macOS, or Photoshop, feel free to use those programs to create the web-ready headshot, thumbnail, or visual portfolio image. You can also use online tools such as RedKetchup to do the image resizing. The following steps go through this process since it is readily available on the web and requires no app installation.

1. In your favorite web browser go to [RedKetchup](https://redketchup.io/image-resizer).

2. Follow the instructions to upload the image.

3. It's best to make the web-ready headshot first, then the thumbnail. The instructions below assume this workflow.

### Create the web-ready headshot

1. If the size of the image is less than 350 KB, you can use the original image instead, and do not need to execute the rest of the steps here.

1. Scroll down and make sure the following properties have the right parameters assigned:

    * Aspect Ratio: Free-form
    * Resize Dimensions:
        - If Height > Width, type "1000". Width will be calculated automatically.
        - If Width > Height, type "750". Height will be calculated automatically.
    * Resample: Magic Kernel
    * Export As: "JPG - JPEG Image"
    * File Name: "-headshot"

1. Click "Download"

1. A preview is shown. In the upper left corner click "Download" (again). The download starts.

1. In the upper left corner click the back arrow. Move on to creating the thumbnail.

### Create the thumbnail

1. Set the Aspect Ratio to Square.

2. A preview of the thumbnail shows a selection rectangle in the shape of a square. Adjust the selection rectangle it so that the head takes up about a quarter of the square's area, and the shoulders are included. Even if you drag the handles to that the selection doesn't look like a square, the website snaps the selection to be square.

3. In the Resize Image section look at Resize Dimensions. If the dimensions listed are less than 300 x 300, move on to the next step. Otherwise, set the Width to "300". Height will follow suit.

4. Make sure the following properties have the right parameters assigned:

    * Resample: Magic Kernel
    * Export As: "JPG - JPEG Image"
    * File Name: "-thumbnail"

1. Click "Download"

1. A preview is shown. In the upper left corner click "Download" (again). The download starts.
