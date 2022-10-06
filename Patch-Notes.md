# [Release 1.0](https://github.com/se310-t6/politicry/releases/tag/v1.0.0) (3pm, Friday 30 September)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features

### Support for Twitter
When enabled, Politicry will detect and blur out Twitter posts containing unwanted words. 

![image](https://user-images.githubusercontent.com/78716153/193818617-76131ac3-f43c-41ef-96a7-d4ac7e28c5ba.png)

### Support for Instagram
When enabled, Politicry will detect and blur out Instagram posts containing unwanted words (in the post text or image caption). 

![image](https://user-images.githubusercontent.com/78716153/193818722-21a2f12d-c150-4726-9a7c-7efc3df89180.png)

### Editable Keywords
The Edit Blocked/Allowed button will now open an editable text area with the currently saved list of keywords. Each word is separated by a comma. Saving the keywords will update the purple keyword tags. 

| Keyword tags | Editable text area |
| -------------| ------------------ | 
| ![normal](https://user-images.githubusercontent.com/78716153/194277126-c9e9349d-b174-4efa-9e2b-ad21ba1b1eac.png) | ![edit](https://user-images.githubusercontent.com/78716153/194277195-0a3d9f81-2f11-4d47-a917-13d965859504.png) |

### Report Button
There is now a link in the extension footer so users can report any issues (e.g. incorrect detections) they are experiencing. This currently leads to the [issue tracker](https://github.com/se310-t6/politicry/issues).

![report](https://user-images.githubusercontent.com/78716153/194277046-6bd2b5c7-a697-4403-8b9a-8668bd8cc841.png)

## Bug Fixes
* Fixed a bug where the previously configured toggle states did not save when the extension was reopened. 
* Fixed a bug where the detection was always enabled, regardless of the configured toggle state. 
* Fixed a bug where post detection did not consider the user’s chosen blocked keywords. 
* Fixed a bug where the linked elements in the extension did not redirect when clicked. 
* Fixed a bug where long keywords would overflow instead of truncate/ellipsize. 
* Fixed a bug where a warning would show when adding the extension to Chrome. 
* Fixed a bug where an unreleased/unimplemented section would show at the bottom of the extension. 

# Release 2.0 (11:59pm, Tuesday 18 October)
**Authors:** Destiny Li, Kiran Chung, Kyle Hensel, Zihan Zhong

## New Features
### politicry.com/report
Instead of opening the repository issue tracker, the “Report an issue” button (located in the extension footer) now opens up [politicry.com/report](http://politicry.com/report). Input fields are automatically filled in with the current extension settings and other device-specific information. Submitting the form will send an email to [support@politicry.com](mailto:support@politicry.com) and our support team will review the issue(s) raised.

![form](https://user-images.githubusercontent.com/78716153/194278039-5ea254b4-7a0e-482a-84c4-aaf5b46e3520.png)


## Bug Fixes
N/A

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
The screenshot below demonstrates what the extension would look like if more platform toggles were added. 

![image](https://user-images.githubusercontent.com/78716153/193820122-45ed1836-bc82-4e3d-b45b-e52bd23923fe.png)

The screenshot below demonstrates what the extension would look like if the width and height of the popup window was increased. 

![image](https://user-images.githubusercontent.com/78716153/193820621-535d7651-c90c-45fb-90d1-15b38923d3df.png)

