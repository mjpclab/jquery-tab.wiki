# Quick Overview
## Changed Options
Options in 1.x | Changed in 2.x
----------------|----------------------
`fnShowPageItem` | Renamed to `fnShowPanelItem`.
`fnHidePageItem` | Renamed to `fnHidePanelItem`.
`showTopLabelContainer` | Renamed to `showHeaderLabelContainer`.
`showBottomLabelContainer` | Renamed to `showFooterLabelContainer`.
`showTopLabelContainer` | Renamed to `showHeaderLabelContainer`.
`showBottomLabelContainer` | Renamed to `showFooterLabelContainer`.
`topLabelContainerClass` | Removed. Now uses "`labelContainerClass`-header".
`bottomLabelContainerClass` | Removed. Now uses "`labelContainerClass`-footer".
`pageContainerTemplate` | Renamed to `panelContainerTemplate`.
`pageContainerClass` | Renamed to `panelContainerClass`.
`pageItemTemplate` | Renamed to `panelItemTemplate`.
`pageItemClass` | Renamed to `panelItemClass`.
`pageItemActiveClass` | Removed. Now uses "`panelItemClass`-active".
`pageItemInactiveClass` | Removed. Now uses "`panelItemClass`-inactive".

## Get Controller
In 1.x:
```javascript
var controller = $('.tab-container').data('jquery-tab-controller');
```

In 2.x, controller is from jquery element data `tab-controller`, without the prefix "jquery-":
```javascript
var controller = $('.tab-container').data('tab-controller');
```

## Changed controller Methods
Options in 1.x | Changed in 2.x
----------------|----------------------
`getTopLabel` | Renamed to `getHeaderLabel`.
`getBottomLabel` | Renamed to `getFooterLabel`.
`getTopBottomLabels` | Renamed to `getHeaderFooterLabels`.
`getPage` | Renamed to `getPanel`.
`addTabPage` | Renamed to `addTabItem`.
`insertTabPage` | Renamed to `insertTabItem`.
