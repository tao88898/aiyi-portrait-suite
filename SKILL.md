## Hard rule — heel floor, user 2026-12-02

Heel ≥ 120 mm, never below 12 cm, measured at size EU 37/38, in every prompt template and every checklist. Below 12 cm is not a reference and not a main model. So Kate is 115 mm at EU 35-37 and 120 mm at EU 38+. Kind templates whose natural height is below the floor carry a guard note and are never the main model.

## Learn the real shoe first

- Study a real product photo before you generate a new heel image.

- Search with `/opt/hatch/bin/image-search` for the exact shoe type the user wants, such as black patent peep toe stiletto heels with a red sole.

- Read the returned descriptions and keep the details that make the shoe real, such as material, toe shape, opening, platform, heel shape and sole colour.

- Compare the search results with the last generated image and write down every difference before you write a new prompt.

- Keep the anatomy notes in `references/heel-anatomy.md` and update that file when a new detail proves useful.

## Build the prompt

- Describe the shoe as a real object first and the wearer second.

- Name the toe as pointed and the opening as a small peep toe that shows only the tips of the toes.

- Name the heel as needle thin and straight, with a small black heel tip, and give its height in the prompt: 120 mm, never below 12 cm, measured at size EU 37/38. Heel shaft about 5 mm, tip a separate small black rubber cap about 5 mm wide, heel directly under the heel cup, straight and unbent with a slight rearward rake, black patent on all four sides.

- Name the platform under the forefoot only when the shoe has one, and name its thickness in plain words. The target shoe has no platform (0 mm); the Very Prive platform is 15 to 20 mm depending on version and belongs to that separate template.

- Name the upper as glossy black patent leather with a deep curved vamp and visible stitching along the topline. Patent shows one single clean highlight band following the curve, no mirrored room or window, no blown hotspot.

- Name the sole as vivid red Pantone 18-1663 TPX as a thin red stripe along the bottom edge only, continuous heel to toe, never a large red block, never red on the heel stem or the upper.

- Name the lining as light tan matte leather that is visible at the opening, inside the peep and at the heel.

- Add the foot position in plain words, such as weight on the ball of the foot under the metatarsal heads, arch raised and heel lifted. Ground contact by pose: standing, both heel tips touching; walking, heel tip hovering or barely kissing, ball lands first.

- Keep the face, clothes and pose from the user request unchanged unless the user asks for a change.

## Check the result like a product photo

- Read the generated image with the read tool before you show it to the user.

- Check the heel first and reject the image in your own notes when the heel looks thick, bent, merged with the leg or missing a tip.

- Check the toe next and reject the image in your own notes when the toe looks round, closed, square or melted into the shoe.

- Check the peep toe opening next and reject the image in your own notes when it shows too much of the foot, no toes at all or toes that look fused.

- Check the sole next and reject the image in your own notes when the red sole is missing, pale, only on part of the shoe, painted on the upper, or painted on the heel stem; the red is a thin stripe along the bottom edge only.

- Check the platform next and reject the image in your own notes when it is missing, uneven or floating above the ground. The target shoe has no platform; a platform on the target shoe is a fail, not a fix.

- Check the count of toes, the count of heels and the contact with the ground, and note any extra or missing part. Ground contact is judged by pose: standing, both heel tips touching; walking, heel tip hovering or barely kissing.

- Check the image against the walking-pose checklist in `references/prompt-templates.md` (8 checks) when the pose is a walk, not only the static checks.

- Tell the user only the checks that failed and what you will change, in one short sentence each.

## Keep learning and iterating

- Log every generation in `references/learning-log.md` with the date, the prompt used, the checks that passed and the checks that failed, and a root-cause label A to E: A framing/geometry conflict, B wording too weak or vague, C cross-model confusion, D model prior or default, E physically impossible in one frame. Same failure twice with the same fix wording means the cause is A or C, not B.

- Change one prompt element at a time after a failure, so you know which change fixed it.

- When a fix works twice, move it into the prompt template in `references/prompt-templates.md` and into the anatomy notes.

- When a fix fails twice, drop it, write why it failed in the learning log and try a different wording.

- Relearn from real photos when the user says the result still looks wrong, and do not repeat the same prompt without a change.

- Keep the user preferences in memory, not in this skill, and read them before each generation.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.
