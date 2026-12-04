# CrisLzy's Website V4

<p align="center"><i>The source code for <a href="https://crislzy.xyz">crislzy.xyz</a></i></p>

## About

This is my personal website, built with Astro. It features my projects, blog, an about me page and some more stuff.

For basic analytics, I use a self-hosted instance of [Umami](https://umami.is).

This project is under the [MIT License](LICENSE).

## Getting Started

To run the website locally:

1. Clone the repository:

   ```bash
   git clone https://github.com/crislazy/v4.git
   cd v4
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

3. Create a `.env` file in the project root and configure your Umami instance:

   ```env
   PUBLIC_UMAMI_URL=https://your-umami-instance.com/script.js
   PUBLIC_UMAMI_ID=your-website-id
   ```

   You can leave these values empty if you don't want to use Umami.

4. Start the development server:

   ```bash
   npm run dev
   ```

5. Open [localhost:4321](http://localhost:4321) in your browser.

## Deployment

This website is configured to deploy to GitHub Pages using GitHub Actions.

If you want to enable Umami tracking in your own deployment, add the following repository variables under **Settings → Secrets and variables → Actions → Variables**:

- `PUBLIC_UMAMI_URL`
- `PUBLIC_UMAMI_ID`

These variables are used during the Astro build process. You can leave them unset if you don't want to use Umami.

**Note:** `.env` files are ignored by Git and should not be committed. Use your own Umami instance and website ID rather than reusing mine.
