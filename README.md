# Polish Visual Lab

A specialized, AI-powered visual laboratory designed for advanced proofreading, polishing, and refining of Chinese novels. Built with React, Vite, and Tailwind CSS.

## Features

- **AI-Driven Text Refinement**: Integrates with LLMs (e.g., Gemini API, SiliconFlow) to intelligently polish text while strictly preserving the original plot.
- **Smart Text Chunking**: Automatically splits long texts into balanced chunks to optimize AI context windows.
- **Visual Diffing**: Provides clear, highlighted views of the original text versus AI-suggested modifications.
- **Second-Pass Review Workflow**: Built-in support for a two-stage editing process, allowing manual review (keep, revise, or delete) of AI suggestions before final application.
- **Robust API Handling**: Automatically handles rate limits (429, 503) and supports API key rotation to ensure smooth processing of large documents.
- **Local Storage**: Processing history and configurations are safely saved locally in your browser.
- **Customizable LLM Parameters**: Easily tweak system prompts, chunk sizes, max tokens, and temperature directly from the UI.

## Tech Stack

- [React 19](https://react.dev/)
- [Vite](https://vitejs.dev/)
- [Tailwind CSS 4](https://tailwindcss.com/)
- [TypeScript](https://www.typescriptlang.org/)

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18 or higher recommended)
- npm, yarn, or pnpm

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/wpuu/polish-visual-lab.git
   cd polish-visual-lab
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the development server:
   ```bash
   npm run dev
   ```

4. Open your browser and navigate to the local URL provided by Vite (usually `http://localhost:5173`).

## Usage

1. **Configure API**: Enter your Gemini API keys (or other compatible endpoints). Multiple keys can be provided for automatic rotation upon hitting rate limits.
2. **Input Text**: Paste the text or novel chapter you want to polish into the source text area.
3. **Adjust Parameters**: Select your preferred model and adjust chunk size, temperature, or the system prompt if needed.
4. **Run**: Click the start button. The system will chunk the text, process it, and display the suggested modifications.
5. **Review & Export**: Review the changes, generate a second-pass review if necessary, and finally export the polished text or modification logs.

## Deployment

This project includes a `vercel.json` file for easy deployment to [Vercel](https://vercel.com/). 

## License

[MIT License](LICENSE)
