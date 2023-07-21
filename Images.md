Images used on the site need to have a few characteristics. Every image that is included the site must be checked for these.

1. **They need to be an appropriate file size.** The largest image files served on this website should be no more than 500 kilobytes (KB), and most of them have even smaller limits. Professional headshots can get up to several megabytes (MB). This is a problem especially for users on spotty WiFi networks or on limited data plans on their phones. Users expect web pages to load quickly, and including images with large file size can contribute to slow load times, especially if there are many of them on a page. (An example on this website is whenever you are showing a list of faculty, or a visual portfolio.)

2. **They need to have appropriate pixel dimensions.** Images that come from a digital camera, or professional headshots, often have really large pixel dimensions (~ 3000 x 2000 pixels). While this is appropriate for print, this is way more than is needed for display on a phone or laptop.

A minor exception: sometimes an image is the appropriate file size, but still has large pixel dimensions. In this case, it's fine to use the original image, though it's probably still a good idea to resize it down to make an even smaller-sized file.

# Quick Guide

|Item|Location|Recommended dimensions|Recommended file size|
|-|-|-|:-:|
|Headshot of a person|```assets/people/[person-slug]/-headshot.jpg```|If height is longer: 1000px<br/>If width is longer: 750px|300KB max|
|Thumbnail of person's headshot|```assets/people/[person-slug]/-thumbnail.jpg```|300px x 300px|40KB max|
|Folder for images of faculty's visual portfolio|```assets/people/[person-slug]/```|For each image: 2000px max for width or height|500KB max|

Online tools

* Resize headshot images and create thumbnails: https://redketchup.io/image-resizer
* Compress visual portfolio images: https://tinyjpg.com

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

1. If the file size is too large, [resize it](#how-do-i-resize-an-image-or-create-a-thumbnail-from-a-headshot).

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

1. If the pixel dimensions are too large, [resize it](#how-do-i-resize-an-image-or-create-a-thumbnail-from-a-headshot). If you are creating a thumbnail from a headshot, the steps are similar. All of this is explained below.

## How do I resize an image, or create a thumbnail from a headshot?

If you are familiar with Preview on macOS, or Photoshop, feel free to use those programs to create the web-ready headshot, thumbnail, or visual portfolio image. You can also use online tools such as RedKetchup to do the image resizing. The following steps go through this process since it is readily available on the web and requires no app installation.

1. In your favorite web browser go to [RedKetchup](https://redketchup.io/image-resizer).

2. Follow the instructions to upload the image.

3. It's best to make the web-ready headshot first, then the thumbnail. The instructions below assume this workflow.

### Create the web-ready headshot

1. Scroll down and make sure the following properties have the right parameters assigned:

    * Aspect Ratio: Free-form
    * Resize Dimensions:
        1. If Width < 750 and Height < 1000, leave both parameters alone. Otherwise proceed to the next steps.
        1. If Height > Width and Height > 1000, type "1000". Width will be calculated automatically. Skip the next step.
        1. At this point, Width > Height and Width > 750. Type "750". Height will be calculated automatically.
    * Resample: Magic Kernel
    * Export As: "JPG - JPEG Image"
    * File Name: "-headshot"

<img width="800" alt="Screenshot 2023-07-21 at 10 53 31 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/1974c95f-ba60-457c-b0e0-b7f184f624ce">
<img width="800" alt="Screenshot 2023-07-21 at 10 54 13 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/5dee7926-fa5c-47ed-82f9-4957620ec91d">

1. Click "Download".

<img width="800" alt="Screenshot 2023-07-21 at 10 57 00 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/45b3f0e0-cbea-409a-9bef-2b2c3da1315f">

1. A preview is shown. In the upper left corner click "Download" (again). The download starts.

    Though this happens rarely, it is possible that the reduced headshot image is still larger than the recommended 300 KB limit. It's ok to go ahead and use the file anyway. A few images going over the limit is ok; we just don't want most of them that way.

1. In the upper left corner click the back arrow. Move on to creating the thumbnail.

### Create the thumbnail

1. Set the Aspect Ratio to Square.

2. A preview of the thumbnail shows a selection rectangle in the shape of a square. Adjust the selection rectangle it so that the head takes up about a third of the square's area, and the shoulders are included. Even if you drag the handles to that the selection doesn't look like a square, the website snaps the selection to be square.

<img width="800" alt="Screenshot 2023-07-21 at 10 59 19 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/8cb976d4-4d31-494b-8d7d-c5fbd08dfa96">

3. In the Resize Image section look at Resize Dimensions. If the dimensions listed are less than 300 x 300, move on to the next step. Otherwise, set the Width to "300". Height will follow suit.

<img width="800" alt="Screenshot 2023-07-21 at 10 59 32 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/2f59a7cb-0463-4cfd-abff-9d742e8c4cc4">

4. Make sure the following properties have the right parameters assigned:

    * Resample: Magic Kernel
    * Export As: "JPG - JPEG Image"
    * File Name: "-thumbnail"

1. Click "Download"

1. A preview is shown. In the upper left corner click "Download" (again). The download starts.

<img width="800" alt="Screenshot 2023-07-21 at 10 59 39 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/9065d6a6-88e4-43b1-b692-d1dec7459000">

### How do I prepare web-ready versions of an artist's visual portfolio?

For a visual portfolio, each image should have large pixel dimensions, yet have a small file size. To do this, I recommend using [tinyJPG](https://tinyjpg.com).

The website will take the uploaded images and compress them down. Sometimes the compression is too much and you may see visual artifacts when you zoom into the picture. In this case, talk to Jon Lee about next steps.

1. Point your web browser to [tinyJPG](https://tinyjpg.com).

1. Drag-and-drop all of the visual portfolio files into the page. Below I'm taking as an example David Daniels' original files.

<img width="1577" alt="Screenshot 2023-07-21 at 11 24 56 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/cdd26d2b-b80e-4d08-bc13-fb04d0d55cd4">

1. Once the site has finished compressing the files, click on download. They will appear in a folder. Place them in the appropriate folder.

<img width="981" alt="Screenshot 2023-07-21 at 11 25 27 AM" src="https://github.com/Amalfi-Festival/amalfi-festival-org/assets/83742/55717a49-7cce-411f-b1f7-c6304a64190a">
