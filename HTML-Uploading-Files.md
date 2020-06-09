## PageModel
Make a public property to hold the uploaded file. You will need to include the AspNetCore.Http class. 
```c#
using Microsoft.AspNetCore.Http; 
```
```c#
public IFormFile ScreenShotPhoto { get; set; }

// Used to get the full path for storing the uploaded photos.  
private readonly IWebHostEnvironment webHostEnvironment;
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

