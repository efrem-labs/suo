# SUO · See What's Real

SUO helps you review photos, video and speech for signs of AI generation on your iPhone. Media analysis and supported provenance checks run on the device. Built by EFREM Labs.

[Download on the App Store](https://apps.apple.com/app/apple-store/id6839510031?pt=129428589&ct=suo_github&mt=8) · [Product website](https://suo.efremlee.com/) · [中文官网](https://suo.efremlee.com/zh/) · [Feedback](https://github.com/efrem-labs/suo/issues)

[![Rain-night pursuit, the SUO launch film](media/poster.jpg)](https://suo.efremlee.com/#film)

[Watch the launch film on the website](https://suo.efremlee.com/#film) or [download the full-width film](media/launch.mp4) (43 seconds, 2624 × 1080).

## Try the evidence from the film

**Video.** The four-second [Rain Walk clip](cases/Rain%20Walk.mp4) is the exact file analysed in the [two-page PDF report](cases/video-report.pdf). Look at the sampled frames on the [video timeline](cases/result-video.webp), then compare the [segment recheck](cases/video-recheck-done.webp). In this clip SUO found AI-generation features in all ten sampled frames. The report includes a SHA-256 fingerprint so another reviewer can verify they have the same file.

**Photo.** Compare the [exported still](cases/rain-arcade.png) with its [image result](cases/result-image.webp). SUO detected visual generation features. The export contained no verifiable source credential. Visual analysis and credential verification answer different questions.

**Speech.** [Listen to the synthesized narration](cases/narration.wav) created for this demonstration from the film's story. Inspect the [speech timeline](cases/result-audio.webp) and [rechecked segment](cases/audio-recheck-done.webp). This illustrates how to examine a passage separately when reviewing a longer recording.

## What a result can tell you

A detection is a clue for further review. Short samples, compression and editing can affect the available evidence. A video timeline represents sampled frames. An unflagged frame or passage cannot establish that the entire recording is authentic. Missing credentials are common after export. A supported, verified credential provides evidence about a signed source claim.

## Follow and give feedback

Star this repository to bookmark SUO. If a timeline, finding or report is hard to interpret, [open an issue](https://github.com/efrem-labs/suo/issues/new) with the sample name, timestamp, expected result and what you saw. Issues are public. Use the examples above or material you have permission to publish. For private feedback, use the contact on the [support page](https://suo-website.pages.dev/support).

© EFREM Labs. The film, demonstration media and product artwork are provided for viewing and evaluation.
