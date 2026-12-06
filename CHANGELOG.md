# Change Logs

## v0.7.1

 - `export`: plain text instead of the whole value object
 - upgrade `@plotdb/srcbuild` and `fedep` ( npm audit: no high / critical left )


## v0.7.0

 - features:
   - presets of tools ( `config.preset` : `minimal` , `basic` ( default ) , `full` ) , each tool can be turned on / off
     by `config.tools` . `config.strict` limits the formats to the enabled tools ( off by default, so stored values
     are kept as they are ) . `config.fullscreen.enabled` / `config.table.enabled` still work.
   - tables by quill-table-up, on by default ( in `basic` ) : insert, resize columns / rows, merge / split cells,
     background and border colors. context menu items by `config.table.menu` . the engine is pluggable ( `table-engines` ); the value records which one
     wrote its tables ( `table` ), and a value from another engine is loaded from its html.
   - resize images: click an image for a frame with a handle; the width is stored as a percentage ( `width` attribute ).
   - upload progress: a bar over each image placeholder, indeterminate while compressing or queued.
   - one image pipeline for the toolbar ( now multiple files ), drop, pasted files and pasted html. dropped / pasted
     files no longer go through a base64 data url first. accepts png, jpeg, gif and webp.
 - bug fix:
   - drop in view mode no longer inserts anything.
   - don't re-enable an already enabled editor ( table-up stacks a second ui on each enable ).
   - tables kept in quill's own table format ( pasted into an older version ) are loaded from html.

## v0.6.1

 - tweaks:
   - the fullscreen popup no longer closes on Escape; it closes only by its close buttons


## v0.6.0

 - features:
   - add a toolbar button to edit in a large popup. available in edit mode only, and can be
     turned off with `config.fullscreen.enabled`.


## v0.5.0

 - features:
   - report the widget as invalid while images are in flight, so submit is blocked until they
     finish. local save is unaffected.
 - bug fix:
   - never re-upload our own loading placeholder. it now carries a `data-mf-ph` marker, and
     placeholders written before that marker existed are recognized by their `data-key` shape.
   - drop placeholders from stored data on load and from the saved value, and write the cleaned
     document back so such a record is repaired on its next save
   - don't upload in view mode or for non-user content changes; the editor is disabled outside
     edit mode
   - treat content holding only images as non-empty: a required image-only field no longer
     reports `required`, and such a value is now stored at all
   - keep the caret, and stop losing input typed while an upload is in flight
   - remove stale placeholders and tell the user when an upload fails
   - keep an uploaded image out of the content if its placeholder was deleted mid-upload
 - tweaks:
   - patch image embeds with a delta instead of rebuilding the document with setContents
   - drop dead `lc.file` / `ext.detail` bookkeeping inherited from @makeform/upload


## v0.4.7

 - upgrade dependencies


## v0.4.6

 - remove unnecessary log


## v0.4.5

 - sanitize quill html before using dompurify
 - add additional dependencies


## v0.4.4

 - use @plotdb/quill for hotfix of XSS issue found in quill (<=2.0.3)


## v0.4.3

 - add file-size op


## v0.4.2

 - support image ops in richtext opset.


## v0.4.1

 - remove unnecessary log


## v0.4.0

 - support image compression. enabled by default


## v0.3.0

 - support character hint feature
 - fix incorrect description about text-length opset min / max options in README


## v0.2.1

 - use local quill lib


## v0.2.0

 - add host `@grantdash/composer`
 - inline Quill style to prevent it from affecting composer editor


## v0.1.0

 - tweak DOM based on updated `@makeform/common` DOM structure.
 - fix bug: empty test doesn't work for content containing only newline.


## v0.0.8

 - add dedicated `richtext` opset.


## v0.0.7

 - limit image size to maximal 100% width to prevent overflow


## v0.0.6

 - workaround: @plotdb/csscope doesn't load quilljs css correctly. use programmatically approach to workaround.
 - support image insertion by pasting, dragging along with a upload indicator


## v0.0.5

 - use italic style for `em`, and make `strong` bolder than default value.


## v0.0.4

 - set word-break to break-all to prevent content overflow 


## v0.0.3

 - remove color picker


## v0.0.2

 - tweak toolbar alignment
 - add colorpicker
 - support view mode


## v0.0.1

init release
