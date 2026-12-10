# Change Logs

## v0.0.6

 - add style presets ( `mod.styles` ): default, curve ( 平滑曲線 ), highlight ( 強調最大變化 ), rank ( 名次 ), colorful ( 多色 ), minimal ( 極簡 )
 - update the empty-data snapshot: the chart core now writes "No data to show" when there is no data
 - sync `pkg.version` in the module with `package.json`


## v0.0.5

 - fix bug: colors were never reset, and in palette mode the legend used per-line keys ( numbered for repeated names ) while lines used names, so they could disagree. colors are now reset and assigned in data order, and the legend uses names like the lines. palette tags still decide the colors of the tagged items. snapshots updated


## v0.0.4

 - specify the `@makechart/base` version in `extend` ( `^0.2.2` ), instead of always loading the latest base ( main )


## v0.0.3

 - add `tabinfo`: descriptions ( en / zh-TW ) of the config sections, shown on the section tabs in the makechart style panel ( needs @plotdb/chart >= 3.17.0 )

## v0.0.2

 - add `desc` ( en / zh-TW ) to the config items, shown under the label in the makechart style panel

## v0.0.1

 - init release: slopegraph on the lite base ( no d3 ), tweens go through `chart.anim`
 - flat table: a `name` dimension and a multiple numeric `value` dimension ( one vertical column per field ),
   plus an optional `category`
 - labels sit directly at both ends of the lines; overlaps are resolved by a 1D dodge ( least-squares ), with
   leader lines to the original position, and low-priority labels are dropped when a column cannot hold them
 - config: coloring ( trend / palette / category ), trend colors and threshold, line ( width, opacity, linear / curve,
   missing value handling ), dot, label ( per-side name / value, inner columns, size, format, dodge, leader, color,
   rank ), column header, baseline, scale ( linear / rank, include zero, reverse ), hover, emphasis, legend, tip, animation
 - zh-TW i18n for the settings
