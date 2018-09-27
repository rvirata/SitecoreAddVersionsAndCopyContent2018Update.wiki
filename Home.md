Welcome to the SitecoreAddVersionsAndCopyContent2018Update wiki!

These are improvements to an existing [SMART TOOLS - ADD VERSION AND COPY CONTENT](https://marketplace.sitecore.net/en/Modules/S/Smart_Tools_Add_Version_and_Copy_Content.aspx)module, originally created by N[NEHEMIAH JEYAKUMAR](https://profile.sitecore.net/profile?userId=h7-qMYQ7yWYTBt1kGaPnJmpj1xrqQmSlR%2felRSKhUJ4%3d)

We made improvements for our one our projects and decided to give back.

With any new problem we need to solve for, always see if the wheel has already been invented, and this case we found the Smart Tools — Add Versions and Copy Content module in the Sitecore Marketplace. It’s a great tool however we needed to update it to work for our version of Sitecore as well as make a couple enhancements to it.

The tool allows:

* It adds a new version to the selected destination language version.
* It copies the content from the source language (context item) to all selected destination language.
*It has the option of including the child items as well.

We wanted to enhance the tool by:

* Allowing it to work on Sitecore 8.2. While the tool copied all the fields, including the rendering templates, which stores the data templates of the controls added to the page, over to the target language on PREM, in Azure the rendering templates were not copied. We had to explicitly copy the rendering templates.
* Enabling the author to see what language versions and how many language versions already existed.




