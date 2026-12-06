# Unscripted Research

**Give it an assumption. It researches it, designs an experiment, runs it, and shows you what it found.**

## Try the live demo

### [Open Unscripted Research](https://rununscripted.com/Hackathon)

The hackathon demo offers a limited number of live experiments per browser.

Unscripted Research helps people test ideas about code, data, and images without writing the experiment themselves.

**Built for everyday people.** You don’t need a technical background to use Research or understand its results. Describe your idea in your own words. Research handles the technical work and explains what it found in plain language, with visual comparisons you can explore.

Our philosophy is simple:

> The simplification of technicality for the masses.

## See how Research works

### 1. Share an assumption

Describe what you want to test, or choose an example to get started.

![Unscripted Research's starting screen with an assumption input and example topics](assets/research-start.png)

### 2. See what the experiment found

Research returns a verdict and measured results you can explore. This WebP test was partly supported: 3 of 6 images met the targets, with a combined file size reduction of 19.8%. Research and testing took 29 seconds in this run. These results apply to this test set.

![A completed Research experiment showing its verdict, measurements, and PNG-to-WebP image comparison](assets/research-results.png)

## Try an assumption

Paste one of these into the demo, or write your own:

- **Images:** Converting PNG images to WebP will make them at least 30% smaller without noticeably changing how they look.
- **Data:** Removing unnecessary spaces and line breaks from JSON will make it at least 20% smaller while preserving exactly the same data.
- **Memory:** Processing a CSV file in chunks will use at least 20% less memory than loading the whole file, while producing exactly the same results.

Research shows what it is doing as it works. The result includes a verdict, measured comparisons, and an expandable explanation of the experiment. Image tests include a visual comparison. Completed tests provide experiment files for inspection where available.

## How we use Modal

- **[Modal Model APIs](https://modal.com/docs/guide/model-apis)** help plan the experiment and explain its findings. For supported code and data assumptions, the agent also writes Python code and reviews the method in a separate model call.
- **[Modal Functions](https://modal.com/docs/guide/scale)** run multiple test cases in parallel.
- **[Modal Sandboxes](https://modal.com/docs/guide/sandboxes)** execute the experiments in isolated environments with network access disabled.
- **[Modal Volumes](https://modal.com/docs/guide/volumes)** store experiment files, measurements, and logs for inspection and download.

Tavily supplies background web sources. The experiment runner measures actual execution, and our application computes the verdict from those measurements. WebP experiments use a dedicated image benchmark. Other supported assumptions use experiments authored by the agent.

## How we evaluate an assumption

We set the target before execution, compare approaches using the same inputs, and look for cases that could challenge the assumption. Agent-authored experiments repeat each approach three times per case. A result can support the assumption, partly support it, contradict it, or remain inconclusive.

Results apply to the data and conditions tested. Generated data is identified, failed trials stay visible, and automated image-quality checks are a proxy for human perception.

## About this submission

We built Research for the **MomenTUM Hackathon** as a new feature of the existing Unscripted product.

**This repository contains documentation, screenshots, and the live demo link only. The application source code remains private.** Experiment code available through the demo describes individual tests, not the application's source code.

Learn more about Unscripted at [rununscripted.com](https://rununscripted.com).
