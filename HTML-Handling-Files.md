# File uploads
## PageModel
Make a public property to hold the uploaded file. You will need to include the AspNetCore.Http class. 
```c#
using Microsoft.AspNetCore.Http; 
```
```c#
[BindProperty]
public IFormFile ScreenShotPhoto { get; set; }

// Used to get the full path for storing the uploaded photos.  
private readonly IWebHostEnvironment webHostEnvironment;
```
Need to change the ctor to add a parameter for webHostEnvironment.
```c#
public editModel(IItemRepository itemRepository, IWebHostEnvironment webHostEnvironment)
{
   this.itemRepository = itemRepository;
   this.webHostEnvironment = webHostEnvironment;
}
```
We will need a way to upload the file.  So, we need a helper method.  
```c#
private string ProcessUploadedFile(IFormFile file)
{
   string uniqueFileName = null;
   if (file != null)
   {
      string uploadsFolder =
         Path.Combine(webHostEnvironment.WebRootPath, "images");
      uniqueFileName = Guid.NewGuid().ToString() + "_" + file.FileName;
      string filePath = Path.Combine(uploadsFolder, uniqueFileName);
      using (var fileStream = new FileStream(filePath, FileMode.Create))
      {
         file.CopyTo(fileStream);
      }
   }
   return uniqueFileName;
}
```
Next, we will want to process the upload if a file is selected for upload in the OnPost method. 
```c#
public IActionResult OnPost()
{
   if (ModelState.IsValid)
   {
      if (ScreenShotPhoto != null)
      {
         if (Item.ScreenShotPath != null)
         {
            string filePath = Path.Combine(webHostEnvironment.WebRootPath, "images", Item.ScreenShotPath);
            System.IO.File.Delete(filePath);
         }
         Item.ScreenShotPath = ProcessUploadedFile(ScreenShotPhoto);
      }
   }
   return Page();
}
```
## CSHTML
Now that we have the back end ready, the front end is very straightforward.  Be sure to include an encryption type in the form tag, it should look like the following. 
```cshtml
<form method="post" class="mt-3" enctype="multipart/form-data">
```
```cshtml
<div class="form-group row spacer-top">
   <label asp-for="ScreenShotPhoto" class="col-sm-2 col-form-label"></label>
   <div class="col-sm-10">
      <div class="custom-file">
         <input asp-for="ScreenShotPhoto" class="custom-file-input form-control" />
         <label class="custom-file-label">Click here to change photo</label>
      </div>
   </div>
<div>
```
# Retrieve File for Display
What goes up must come down.  So once a file is uploaded an associated with a record then we must be able to read the record and display the file.  First, we need to figure out the file path.
```cshtml
@{
    ViewData["Title"] = "Edit";
    var pageHeader = Model.Item.Id > 0 ? "Edit Catalog Item" : "Create Catalog Item";
    var screenShotPath = "~/images/" + (Model.Item.ScreenShotPath ?? "noimage.png");
}
```
Next, you will need to place the image somewhere on the page.  
```cshtml
<div class="form-group row col-sm-4 offset-4">
   <img class="imageThumbnail" src="@screenShotPath" asp-append-version="true" />
</div>
```

