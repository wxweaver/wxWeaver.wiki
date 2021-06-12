The following [book controls] are currently supported:
- [wxNotebook]
- [wxAuiNotebook]
- [wxChoicebook]
- [wxListbook]
- [wxSimplebook]
- [wxToolbook]
- [wxTreebook]

They supports bitmaps or [wxImageList]' images, except for [wxChoicebook] which is not using [wxBitmapCombobox] as controller, and [wxSimplebook].\
When using bitmaps the `bitmapsize` property is used to set all bitmap images size used for the widget.\
When a [wxImageList] is added, the `bitmapsize` is ignored, this to simplify the code generated, specially [wxXRC], and images will be displayed immediately using the default [wxImageList] default `size` property value and using the page `image` index property. 

[book controls]:    https://docs.wxwidgets.org/stable/overview_bookctrl.html
[wxNotebook]:       https://docs.wxwidgets.org/stable/classwx_notebook.html
[wxAuiNotebook]:    https://docs.wxwidgets.org/stable/classwx_aui_notebook.html
[wxChoicebook]:     https://docs.wxwidgets.org/stable/classwx_choicebook.html
[wxListbook]:       https://docs.wxwidgets.org/stable/classwx_listbook.html
[wxSimplebook]:     https://docs.wxwidgets.org/stable/classwx_simplebook.html
[wxToolbook]:       https://docs.wxwidgets.org/stable/classwx_toolbook.html
[wxTreebook]:       https://docs.wxwidgets.org/stable/classwx_treebook.html
[wxImageList]:      https://docs.wxwidgets.org/stable/classwx_image_list.html
[wxBitmapCombobox]: https://docs.wxwidgets.org/stable/classwx_bitmap_combo_box.html
[wxXRC]:            https://docs.wxwidgets.org/stable/overview_xrcformat.html#overview_xrcformat_type_imagelist
