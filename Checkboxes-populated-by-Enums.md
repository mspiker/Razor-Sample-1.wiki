# Basic Usage
Insert content here on how to bind to a single checkbox when the use-case presents.  
# Advanced
## Use-Case
Given an enum I want to populate a list of choices and bind those to a list of checkboxes.  I also want to make sure when loading the list I select all the checkboxes that apply for that record.    
### Enumeration
Below is the enumeration I want to display.
```c#
using System.ComponentModel.DataAnnotations;

namespace MyProject.Models.Enum
{
  public enum Topics
  {
    [Display(Name = "Programming")]
    Programming = 1,
    [Display(Name = "Meteorology")]
    Meto = 2,
    [Display(Name = "Star Wars")]
    StarWars = 3
  }
}
```
### Page Model
We will first make a property available to hold the list.  
```c#
[BindProperty]
public List<Topics> TopicList { get; set; }
```
When the page posts back we can then simply set the property of the repository class with the user selections.
```c#
public IActionResult OnPost()
{
  if (ModelState.IsValid)
  {
    Item.TopicsList = TopicList;
  }
  return Page();
}
```
### CSHTML
Now that we have our page model ready, lets focus on the HTML.
```cshtml
<label class="col-form-label col-form-label-lg">Topics to pick from</label>
@foreach (Topics topic in Enum.GetValues(typeof(Topics)))
{
  var topicId = (int)topic;
  var topicDisplay = Services.EnumHelper<Topics>.GetDisplayValue(topic);
  var topicSelected = "";
  if (Model.Item.Topics != null) {
    topicSelected = (Model.Item.Topics.Contains(topic) ? "checked" : "");
  }
  <div class="form-check">
    <label class="form-check-label">
      <input class="form-check-input" name="Topics" type="checkbox" value="@topicId" @topicSelected />
      @topicDisplay
    </label>
  </div>
}
```
