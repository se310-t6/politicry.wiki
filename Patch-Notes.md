# [Release 2.0](https://github.com/se310-t6/politicry/releases/tag/v2.0.0) (11:59pm, Tuesday 18 October)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features
### Support for Facebook
When enabled, Politicry will now detect and blur out Facebook posts containing unwanted words. 

![image](https://user-images.githubusercontent.com/78716153/195057840-ed6d9d5e-c209-49b0-aa57-c5976b534d66.png)

### politicry.com/report
Instead of opening the repository issue tracker, the "Report an issue" button (located in the extension footer) now opens up [politicry.com/report](http://politicry.com/report). Input fields are automatically filled in with the current extension settings and other device-specific information. Submitting the form will send an email to [support@politicry.com](mailto:support@politicry.com) and our support team will review the issue(s) raised.

![form](https://user-images.githubusercontent.com/78716153/194278039-5ea254b4-7a0e-482a-84c4-aaf5b46e3520.png)

### politicry.com/help
The added help page contains instructions on how to set up and use the extension. The `Help & Documentation` button in the extension footer now links to this page. This will help users more quickly learn how to use the extension.

![image](https://user-images.githubusercontent.com/78716153/194737749-785edbda-282c-4ce8-91aa-531159e0d7f8.png)

### Allowed words
The allowed words now serve a purpose. A post containing both an allowed and blocked word will not be blurred. 

## Bug Fixes
- Fixed a bug where Twitter images and videos did not blur (only the text would blur).
- Fixed a bug where the Twitter logo appeared stretched. 

## UI Updates
- The blocked keywords tab is now selected by default. 
- Added tooltips to each platform icon and the global toggle. 
- Added hover states and/or animations to all buttons. 

## Layout Refactor
### Why a refactor was needed
Previously, many elements in the extension UI used absolute positioning (and fixed sizing). This meant additions to the UI in the future would be difficult and more manual. I imagine one would need to use a "trial-and-error" approach on the pixel positioning of the new element. This may not have been a problem in the past as the design has remained relatively constant. There also has been no need to support different screen sizes because the extension pop-up dimensions are fixed. Previous developers may have chosen absolute positioning (and fixed sizing) as a technical shortcut to create something presentable before the deadline. 

### Changes made
To repay the technical debt caused by absolute positioning (and fixed sizing), a number of  CSS properties were added, removed or modified to convey the intended positioning, sizing and spacing. Below is an overview of the changes. 

* Removed all instances of absolute positioning and replaced this with the flexible equivalent. 
* Removed all instances of fixed sizing where the size should depend on its parent container and surrounding elements and replaced this with the flexible equivalent.
* Added margins/padding/gaps where appropriate to preserve the spacing. 

For more in-depth and technical details of the refactor, please see [PR #98](https://github.com/se310-t6/politicry/pull/98).

### Improvements to the code quality
#### Modifiability

* New elements can be nested under the appropriate parent HTML tag. The parent container will expand to accommodate the new element. There will be no need to specify the width, height, and x or y coordinates of the element. This will also save time as developers will not need to verify the width, height or coordinate values through trial-and-error. 
* Adjustments to spacing or sizing will only need to be made in one place (and one line of code). Affected elements will automatically reposition and resize to preserve the intended layout. 

#### Understandability

* It will be easier to predict where elements should appear just by looking at the popup layout file and without building the extension. 
* The source code reduced in size by ~50 LOC during the refactoring as the position and size for some elements derived from their surrounding elements. A smaller layout file is generally easier to read and understand than a longer one. 

#### Correctness

* Manual and absolute assignments to positioning or sizing are prone to human error. Any incorrect positioning or sizing (e.g. off-by-one pixel) present in the original extension UI should have been fixed during the refactoring; elements are now dynamically rendered to suit the intended positioning and sizing. 

### Screenshots
The screenshot below demonstrates what the extension would look like if more platform toggles were added and if the extension size was increased.
| Add platforms | Increase size |
| -------------| ------------------ | 
| ![image](https://user-images.githubusercontent.com/78716153/194738250-5579ff68-c215-4aaf-8103-e5c1196a83b1.png) | ![image](https://user-images.githubusercontent.com/78716153/194738254-a4744a10-febc-4c87-8f16-e25caaf62de8.png) | 

# [Release 1.0](https://github.com/se310-t6/politicry/releases/tag/v1.0.0) (3pm, Friday 30 September)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features

### Support for Twitter
When enabled, Politicry will now detect and blur out Twitter posts containing unwanted words. 

![image](https://user-images.githubusercontent.com/78716153/193818617-76131ac3-f43c-41ef-96a7-d4ac7e28c5ba.png)

### Support for Instagram
When enabled, Politicry will now detect and blur out Instagram posts containing unwanted words (in the post text or image caption). 

![image](https://user-images.githubusercontent.com/78716153/195061044-8b5848fe-147f-4387-a824-7e55910f9a81.png)

### Editable Keywords
The Edit Blocked/Allowed button will now open an editable text area with the currently saved list of keywords. Each word is separated by a comma. Saving the keywords will update the purple keyword tags. 

| Keyword tags | Editable text area |
| -------------| ------------------ | 
| ![normal](https://user-images.githubusercontent.com/78716153/194277126-c9e9349d-b174-4efa-9e2b-ad21ba1b1eac.png) | ![edit](https://user-images.githubusercontent.com/78716153/194277195-0a3d9f81-2f11-4d47-a917-13d965859504.png) |

### Report Button
There is now a link in the extension footer so users can report any issues (e.g. incorrect detections) they are experiencing. This currently leads to the [issue tracker](https://github.com/se310-t6/politicry/issues).

![report](https://user-images.githubusercontent.com/78716153/194277046-6bd2b5c7-a697-4403-8b9a-8668bd8cc841.png)

## UI Updates
- Long keywords will truncate and end with an ellipsis. 
- Removed the "Connect to our backend" section. This was an unreleased and unimplemented feature that was not yet intended for release. 

## Bug Fixes
* Fixed a bug where the previously configured toggle states did not save when the extension was reopened. 
* Fixed a bug where the detection was always enabled, regardless of the configured toggle state. 
* Fixed a bug where post detection did not consider the user’s chosen blocked keywords. 
* Fixed a bug where the linked elements in the extension did not redirect when clicked. 
* Fixed a bug where a warning would show when adding the extension to Chrome. 