
The website understands that a person is either a member of **faculty** or **staff**. Faculty members can be staff.

# Quick Guide

|Item|Location|
|-|-|
|Bio of faculty, instructor, or staff|```_people/```|
|Staff member|```_data/staff.yaml```|
|Headshot of a person|```assets/people/[person-slug]/-headshot.jpg```|
|Thumbnail of person's headshot|```assets/people/[person-slug]/-thumbnail.jpg```|
|Folder for images of faculty's visual portfolio|```assets/people/[person-slug]/```|

# Help me!

## Where do I add people to the festival?

1. Add the person as a new member of the [faculty](#how-do-i-add-a-new-member-of-the-faculty) or [staff](#how-do-i-add-a-new-person-to-the-staff).
2. Link that person to a [festival program](#how-do-i-link-a-faculty-to-a-festival-program) or the [staff page](#how-do-i-link-a-faculty-to-the-staff-page).

## How do I add a new member of the faculty?

1. First, *determine the* **person slug**, which is how they are referenced elsewhere on the site. To do this:

    |Rule|Example|
    |-|-|
    |Start with the full person's name, using proper capitalization.|```Jacqueline du Pré```|
    |Remove accents.| → ```Jacqueline du Pre```|
    |Replace all spaces with hyphens.| → ```Jacqueline-du-Pre``` |

1. Either *make a copy* of ```_people/_TEMPLATE.md``` or another faculty's file in a similar program. For example, if the new faculty is in the piano program, copy an existing piano faculty's file.

1. *Rename the file* with the faculty slug. Check capitalization. Make sure it ends with the ```.md``` extension.

    > ```_people/Jacqueline-du-Pre.md```

1. *Fill in the data of the relevant fields in the front matter, and add the bio.* For more information look at ```_people/_TEMPLATE.md```. If there is no data for a specific field, remove that entire line. I suggest also removing lines that are blank or are only comments (the first character of the line starts with ```#```). Some fields reference images, discussed below.
1. *Create a new folder* inside ```assets/people/``` named with the faculty slug. Check capitalization.

    > ```assets/people/Jacqueline-du-Pre/```

1. *Add their* **headshot image** to their folder. The headshot is used on the person's bio page:

    1. Make sure the headshot image is *[properly sized](#adjusting-images).*

    1. *Move the image file* to the folder, and *rename it* to ```-headshot.jpg```. (Be sure to include the hyphen as a prefix)

        > ```assets/people/Jacqueline-du-Pre/-headshot.jpg```

1. *Add their* **thumbnail image** to their folder. The thumbnail is used whenever they are mentioned elsewhere on the website:

    1. *[Create one](#adjusting-images)* from their headshot image.

    1. *Move the image file* to the folder, and *rename it* to ```-thumbnail.jpg```. (Be sure to include the hyphen as a prefix)

        > ```assets/people/Jacqueline-du-Pre/-thumbnail.jpg```

1. If the faculty has a visual portfolio, *move those image files* to the folder.

    > ```
    > assets/people/Jacqueline-du-Pre/41 large.jpg
    > assets/people/Jacqueline-du-Pre/DSC09713.jpg
    > ```

    1. Make sure each of those images are *[properly sized](#adjusting-images).*

    1. Optionally, *rename* the files if that makes it easier for you to reference them in a later step.

    1. Reference the filenames in the front matter under ```portfolio``` in order.

        > ```
        > ---
        > portfolio:
        >     - 41 large.jpg
        >     - DSC09713.jpg
        >     ...
        > ---
        > ```

## How do I add a new person to the staff?

Add a new entry, in order, in ```_data/staff.yaml```.

## How do I link a faculty to a festival program?

Add the faculty to a session in the program by using their faculty slug. List the faculty in order.

> ```
> ---
> sessions:
>     -   session-name: ...
>         faculty:
>             -   Person-1
>             -   Jacqueline-du-Pre
>             -   Person-2
>         associate-faculty:
>             -   Person-3
>             -   Person-4
> ---
> ```

More details are in ```_people/_template.md```.

## How do I link a faculty to the staff page?

Details are in ```_data/staff.yaml```.