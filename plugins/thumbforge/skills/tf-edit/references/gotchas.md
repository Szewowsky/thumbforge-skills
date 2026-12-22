# tf-edit gotchas

Use the smallest instruction that accomplishes the user request, then add only
the safety constraints needed for the current image.

## Identity

- For face edits, preserve facial identity exactly from the attached face
  reference or existing image.
- Reattach available face refs with `--refs` when the edit changes a person.
- Two-person images keep primary/host first and secondary/guest second. Do not
  swap subjects.
- Avoid describing facial hair, age, or other identity traits from memory; let
  the reference image carry identity.

## Gestures and anatomy

- Describe the whole arm, not only the fingers: whose hand it is (left or right
  from the person's own perspective), where in the frame the shoulder comes out,
  which way the forearm runs, and what each finger touches.
- When the elbow is out of frame, name the point where the forearm crosses the
  frame edge. Find that point in your own image; it differs in every composition.
- A helper photo of a hand gives the grip only. Copying its angle and silhouette
  also copies the viewpoint of a person standing behind the camera, and the hand
  stops belonging to the subject.
- A believable grip in close-up does not prove the arm is right. Trace the arm in
  the full frame first.

Example for a person facing the camera with a mug (positions fit that frame only):
"The hand belongs to the person's own RIGHT arm. The shoulder is on the LEFT side
of the image, the elbow sits just below the frame, the forearm crosses the bottom
edge at about one third of the width and rises diagonally toward the center. Four
fingers go through the handle, the thumb rests on top of it."

## Text

- Keep all readable text inside the central 85% safe-zone.
- Restate edge padding and shrink/auto-scale when the request changes headline
  size, placement, or wording.
- Do not cover the bottom-right timestamp corner.
- Non-ASCII text is risky; use the existing rendered text when possible and
  inspect at final quality before accepting.

## Composition

- Preserve the existing composition unless the user explicitly asks to change it.
- Do not turn an instruction edit into a new thumbnail concept.
- This skill is instruction-only. Do not use mask, region-painting, or
  region-from-description flows here.
