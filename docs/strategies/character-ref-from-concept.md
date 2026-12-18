# Character reference from concept art

Build a character's first reference sheet when the character exists only as a brief and concept art. Untested as a whole.

## When to use it

Use it when no image of the character exists in the series' design and finished look: there is a description in the brief, and at most a painting or a sketch. A concept painting settles what the character is but leaves the forms loose and carries its own brushwork, so it is not sent on: its semantics are.

Do not use it when a reference of the character already exists. Send that reference instead, such as through a material conversion. Interpreting an image you could send loses its forms.

## The steps

Each step waits for the user to approve its result. Record every skill and template used in each spec's `made_with`.

1. **Read the brief.** Get the series' brief and its style guide; the user supplies the guide or points to it. Take the character's description from the brief or the user's words.
2. **Paint the character.** Use concept-artwork. With only words, make an ideation painting of a moment the character is clearly seen in. With the user's drawing, make a character study from it. Show the paintings; the user chooses the one that settles the character.
3. **Interpret the chosen painting.** Use interpret-media's request interpretation on the chosen concept-artwork request. Its record names the painting medium, so none of the painting's look is carried. Describe only the character, in the subject fields:
   - Name each exaggeration and its size, such as eyes about twice a real person's. Words alone must hold the forms the painting showed.
   - Leave unstated what the painting leaves loose or does not show, such as the back of a costume.

   Show the interpretation; the user corrects it.
4. **Make the reference sheet.** Use character-reference's reference sheet template:
   - the interpretation's subject lines as `{{character}}`;
   - the series' style guide in `{{brief}}`;
   - the series' medium in `{{medium}}`;
   - no image attached.

   The painting is not sent, so its brushwork and loose forms cannot pull the sheet toward the painting.
5. **Keep it.** The sheet the user approves goes into the series' brief. It is the character's base reference from then on: for model sheets, test footage, staging, and shots.

## Check

- The sheet keeps what the chosen painting settled: the silhouette, the costume, and the colours.
- Every exaggeration is at the size the interpretation states. A face normalized toward ordinary proportions means the interpretation did not state its sizes exactly enough.
- Nothing of the painting's brushwork reaches the sheet.
- The views the painting never showed, such as the back, are what the user expects. Ask before treating them as settled.
