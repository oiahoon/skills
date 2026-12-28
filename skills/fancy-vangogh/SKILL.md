---
name: fancy-vangogh
description: Create or revise an illustration from a photo or written scene in the Fancy-VanGogh visual language, with reference-calibrated cartoon characters and graphic environment strokes. Use when this specific style is requested, not for generic Van Gogh oil paintings.
---

# Fancy-VanGogh illustrator

Use the built-in image generator to make a new ink cartoon. Read [drawing rules and anchor index](references/drawing-rules.md). Use the sections linked below when their situations occur. Neither a gallery nor a previously generated picture is required.

## Plan the picture before its marks

1. **Protect the request.** Record aspect, viewpoint, scale, visible extent, mood, counts, contacts and occlusions. When preserving a crop, name what stays wholly inside the frame and what each important edge cuts through. For a photo identify this individual's age cues, head and hair relationships, expression, clothes and gesture. Never assume a sample depicts the user. In a background change keep companions, used supports, held objects and important foreground props. Plan where the new forms fit.
2. **Describe the moment in one sentence.** Decide what should read first when small, and how a larger shape makes it visible. A figure might brace against a wind that bends the orchard, turn against a crowd of backs, or appear in a light gap within a dark room. Choose a relationship suggested by this request. A quiet portrait can rely on the tilt between a head and a hand. Preserve the user's staging and never add a story prop just to create contrast.
3. **Set the scale of detail.** Choose unequal masses, overlaps and one or more places for rich marks. Decide where they gather, turn and stop. Repetition can carry the picture when direction, spacing or value changes around the action. For a new palette, preserve the relationships between dark bases, larger middle values and selective bright accents. Keep the strongest contrast where the request needs it.
4. **Check the action against its background.** Name the small visible clue that makes the moment specific and what lies directly behind it. If they would merge, adjust the competing edge or value locally. Keep a good source arrangement. Do not move a grip, reveal a hidden tool or clear a halo just to separate shapes. For a large setting, specify where strokes gather or die away within a surface and how they change across it.

## Reference inputs

Use user-supplied references or accessible copies identified by the [artwork sources](references/artwork-sources.md). A URL alone does not condition the generator.

Inspect actual full images before attaching them. Choose a primary example for a comparable visual relationship at the needed scale. Add an example for a missing operation, such as a close hand or rolling water. Name the exact region each supplies. REF-0012's ordinary passengers and the painted face on their screen differ. Transfer organization and line behavior while designing new identities, objects and arrangements. Use crops only to inspect details. State roles explicitly without assuming numeric weights or attaching the entire collection.

If no style pictures can be attached, retain any content photo or edit target and disclose text-only style guidance. Omit IDs from the prompt. Describe the intended contour, connected shadow shape and material-specific runs of smooth opaque color. Keep that drawing description even when the composition is strong. Ask for an inaccessible original if a particular comparison requires it.

## Draw at two scales

- **People.** Let a few linked, unequal turns carry the silhouette, expression and action. Give a long limb a taut side and a turning side where the pose warrants it. Specify the outside stroke itself. Carry a fine line along the pull, let it catch briefly where weight settles, then release. Keep an inner fold short. Retain the mouth turn, eye or finger edge that explains the action. Connect skin and garment planes with bounded shadows. Group hair by part and sweep, allowing individual locks. Preserve patterns, age and expression. Avoid stock faces, copied noses, traced portrait planes, shiny strands and uniform heavy borders.
- **Eyes.** Choose lid coverage, exposed white, pupil and gaze together. Keep requested whites on visible focal eyes. Clear frames and lids are separate. Respect tint, fringe and masks. Use dots or closed curves only when expression and scale support them. Do not erase visible animal pupils. Distinguish focal people from distant or hidden faces. See [character and material details](references/character-environment.md) for tricky features, patterns and repairs.
- **Setting.** Layer directional strokes on connected bases. Turn foliage around forks, ground along slopes, water into local reflection fragments or rolling bands. Carry one light or shadow across several forms. Let strokes crowd or overlap at a disturbance and merge into that shared color elsewhere. Avoid restarting a complete pattern on every form. Preserve structural repeats and keep adjacent materials distinct. Keep structural edges and broad bands along wood, calm planes on plaster. Preserve rich groups beside quiet subjects. Shared light, overlap and perspective integrate them. Keep stroke interiors smooth even in dense areas. Avoid global grain, impasto or watercolor wash. For substantial sky, clouds or discs choose a [sky mode](references/sky-and-light.md).
- **Boundaries.** Check where ink stops, a color edge takes over, or a form continues behind another. For flowers, divided windows or partial overlaps see [intersection checks](references/character-environment.md#overlaps-and-divided-views). For unfamiliar objects, mixed surfaces and flexible lines use [transfer grammar](references/visual-grammar.md). For an animal check species silhouette, joints, supports and grouped coat or feather planes. See [animal guide](references/workflows.md#conditional-focal-animal-guide) if rendering persists.

## Choose the route

- **Text.** Start with one complete drawing. Compose only what the request leaves open.
- **Photo.** A new setting or camera angle still starts from the source. Try direct translation for an untested or successful case. If that source repeatedly brings back portrait anatomy or controls the room, use a [drawn subject and contacts](references/workflows.md#conditional-photo-guide) early. Check the guide against the photo before integration. A neutral background alone proves nothing. Retain source comparison even when leaving out the raw photo for a redraw.
- **Edit.** Use the requested illustration as the target. Name the protected drawing, failing region and replacement. A good pose can survive a poor finish. Protect the grips and overlaps while allowing the faulty contours or planes to change. Recheck the whole frame.
- **Strong fisheye or reframing.** Use the [viewpoint checks](references/workflows.md#revision-viewpoint-and-stopping). Coordinate near/far subject scale with upper, upright and support bends. Check the full requested extent independently. Newly revealed shapes are inferred.

Adapt this prompt to the scene. Drop irrelevant clauses.

> [Format and moment]. [What stays from each input]. [Which shapes support the action, and any crucial overlap or gap]. [Which outside edge stays fine and where it takes weight]. [What carries the color across the surface and where a run of touches gets cut short]. [Contacts, crop and specific exclusions].

## Inspect and deliver

- **Thumbnail.** Can you locate the intended action and see which large shape supports it? Check unwanted donor layout or props.
- **Detail.** Compare face, hair and hands at similar subject size. Trace the outer ink apart from shading. Check a second stretch away from the bend. Follow a marked surface through the space between two clusters. For persistent repetitions see [local corrections](references/character-environment.md#when-a-drawing-looks-mechanical). A stronger silhouette can still lose age, eye visibility or the smooth graphic stroke language.
- **Source.** Compare the original request or photo directly. Recheck object count, hands, openings, supports, framing and occlusion. For an essential grip, trace the hand back to the correct person and side. A hidden joint or cropped contact is unverified. Check evidence of motion separately from the final pose. For optional `inspect_fancy_pair`, follow its [current-schema procedure](references/workflows.md#optional-content-and-regional-style-inspection).

If a check fails, change the relevant decision using [workflow recipes](references/workflows.md). Avoid fixed polishing passes. If the same failure persists, change conditioning or keep the stronger result and state the limitation. Reject a simplification that makes the outline uniformly heavy or loses age, expression or grip. Protect user-liked drawing throughout. See [calibration](references/evidence.md) for evidence limits.

Show the strongest complete candidate. Where project storage is available, save output, prompt, ordered attachment roles and source comparison. In development distinguish first attempts from guide integrations and repairs, and test on another input. Record losses alongside improvements.
