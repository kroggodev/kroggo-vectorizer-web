# Kroggo Vectorizer — web

[Open the web app](https://kroggodev.github.io/kroggo-vectorizer-web/).

This repository hosts the compiled distribution of Kroggo Vectorizer, not the private development repository. Inkvec 0.3.6 runs locally through WebAssembly in a Web Worker. No account or image uploads. Optional logo restoration uses ONNX Runtime Web and the official Inkvec denoiser. Its pinned assets are checked at deploy time, served as static files from the same origin, and loaded by the browser only when restoration is needed. License notices are available under wasm/licenses/ and wasm/restore/.

The versioned compressed distribution is reconstructed and verified by GitHub Actions before deployment. The public binary assets are deliberately separate from the private source and research history.
