## 1. Create copy of Event-Template
- Navigate to the '**events**' subdirectory.
- Open the '**event-template.md**' file.
- On the top right panel, click '**copy**' to copy the raw file.

<img width="250" alt="event-10" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/cc74e372-37e5-4395-890f-035309ebbb81">


## 2. Create a New File
- Navigate back to the '**events**' subdirectory.
- On the top-right panel, click '**Add file**' > '**Create new file**'.
<img width="250" alt="event-11" src="https://github.com/SpokenWebAlberta/sandbox/assets/13421476/376f69e7-bfc1-44c7-8c28-36c5ec7bdb56">


- Give the file a new title.
<br>**Note: Must end in .md (eg. Symposium.md)**

<img width="500" alt="Event-4" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/f957d690-0751-4b0f-a494-b7aa0d341419">


## 3. Paste Code
- In the upper-right corner, click the pencil icon to edit file.

<img width="252" alt="Event-6" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/b11efc21-cc35-4a22-b5b8-5dc53243cbd3">

- Paste template code into the main body.


## 4. Update Metadata
**Check Layout is “event”**

<img width="498" alt="Event-8" src="https://github.com/cmiya/spokenweb-ualberta/assets/13421476/06f01f61-7fd7-4e1b-93d5-64ad40a2ccf0">


**Fill out the Following Metadata Categories**
- title
- event_date
- event_end
- event_location
- permalink
- featured_image

## 5. Add Images
### Upload Images
- In the main directory, navigate to the '**img**' subfolder.
- Click '**add File**' > '**Upload files**.'
- Drag and drop image files into the folder.
<br>**Note: make sure image titles have NO spaces.**

### Update Featured Image
- On the event page, add the image filename to the '**featured_image**' metadata category.
- **e.g.**
```featured_image: /img/Symposium-Logo-Black-nobg.png```

### Add Images to Event Page
- Images are added to Markdown pages using HTML.
- Use the following syntax:
- **e.g.**
```
<div class = "figure">
  <img src="{{ '/img/Kit-Dobson.jpeg' | absolute_url }}" width="600" />
</div>
```



## 6. Add Registration Button
- In Markdown, buttons are added using a class and CSS styling.
- Use the following syntax (below) to create a registration button.
- In the brackets, replace 'https://examplelink.com' with your own link.
- **e.g.**
```[Register](https://examplelink.com){: .btn2}```

## 7. Save Changes
- See: [Saving Changes](https://github.com/SpokenWebAlberta/spokenweb-ualberta/wiki/Saving-Changes)