# Change Logs

## v0.0.5

 - fix bug: without palette tags, the 5 position bands got interpolated colors that changed with the number of items, because names had taken the palette colors first. the bands now use the first 5 palette colors; with tags, colors are assigned to names in order on every draw ( also when only the palette changes ). refresh the lock ( @plotdb/chart 3.19.0: names skip colors reserved by tags ). palette tags still decide the colors of the tagged items. snapshots updated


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
