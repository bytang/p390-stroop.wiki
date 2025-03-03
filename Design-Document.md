Our final Stroop experiment script will lead the participant through the following stages in order:

1. Disclosure
2. Main Instructions
  - What is the task?
  - What are the controls?
  - Example stimuli and responses
3. Practice trials
  - Retry if wrong input
4. Real trials
5. Conclusion and Thanks

There should be a crosshair on screen for the participant to know where the word will appear. There should be transition screens between stages as needed.

As of 2025-02-27 the script is structured as follows:

- Create a fullscreen pygame window
- Read experiment trials from csv
- Display instructions
- Go through all trials
- Export measurements to csv

![stroop-flow drawio](https://github.com/user-attachments/assets/a54747a1-3219-448d-85d3-34dcaba4834f)