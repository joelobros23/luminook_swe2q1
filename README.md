# LumiNook - AXKZYIK

---

<p align="center">
  <a href="#about-the-project">About</a> •
  <a href="#key-features">Features</a> •
  <a href="#getting-started">Installation</a> •
  <a href="#contributing">Contribute</a> •
  <a href="#license">License</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Ruby-3.2.2-red.svg" alt="Ruby Version">
  <img src="https://img.shields.io/badge/Rails-7.1.3-blue.svg" alt="Rails Version">
  <img src="https://img.shields.io/badge/PostgreSQL-14.x-blue.svg" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/Sidekiq-7.0-green.svg" alt="Sidekiq">
  <img src="https://img.shields.io/badge/Tests-Passing-brightgreen.svg" alt="Test Status">
  <img src="https://img.shields.io/github/license/username/repo-name?style=flat-square" alt="License">
</p>

---

## 🌟 About LumiNook - AXKZYIK

Welcome to **LumiNook - AXKZYIK**, a groundbreaking Ruby on Rails platform meticulously crafted to be the ultimate digital sanctuary for creators, curators, and connoisseurs of light-infused digital experiences. More than just a website, LumiNook is an ecosystem designed to illuminate the finest, most unique, and visually captivating digital assets, fostering a vibrant community where discovery and connection thrive. The "AXKZYIK" designation represents this specific deployment's advanced, experimental, and unique technological stack and ambition – a beacon of innovation in the digital landscape.

### Our Vision

In an increasingly saturated digital world, LumiNook stands as a curated haven. Our vision is to empower creators by providing them with a sophisticated, intuitive, and beautiful platform to showcase their work, reach a discerning audience, and cultivate meaningful interactions. For users, LumiNook offers an escape into a meticulously organized gallery of digital wonders, where every click can lead to a new revelation, a source of inspiration, or an opportunity to acquire something truly extraordinary.

We believe in the power of quality over quantity, the beauty of genuine connection, and the thrill of discovering hidden gems. LumiNook is built on the principles of aesthetic excellence, robust functionality, and a user-centric design that prioritizes both simplicity and profound depth.

### Why Ruby on Rails?

LumiNook leverages the formidable power and elegance of Ruby on Rails for its core architecture for several compelling reasons:

*   **Rapid Development & Iteration:** Rails' "convention over configuration" philosophy allows us to build and iterate on complex features with remarkable speed, bringing innovative ideas to life efficiently.
*   **Robust & Scalable Ecosystem:** With a mature and extensive ecosystem of gems, Rails provides battle-tested solutions for common web development challenges, from authentication to background processing, ensuring LumiNook is both stable and capable of scaling with its growing community.
*   **Developer Happiness:** The clarity, readability, and object-oriented nature of Ruby, coupled with Rails' opinionated structure, foster a productive and enjoyable development environment, leading to higher quality code and faster delivery.
*   **Security & Maintainability:** Rails' built-in security features and emphasis on clean architecture contribute to a highly secure and maintainable codebase, crucial for a platform dealing with valuable digital assets and user data.

### Core Philosophy

*   **Curated Excellence:** Every piece of content on LumiNook undergoes a community-driven and algorithmic curation process, ensuring a high standard of quality and relevance.
*   **Creator Empowerment:** We provide tools and features that celebrate creators, allowing them to monetize their work fairly and connect directly with their audience.
*   **Community-Driven Discovery:** Features like personalized feeds, collaborative collections, and interactive forums foster a sense of belonging and make discovery an engaging, social experience.
*   **Seamless User Experience:** From intuitive navigation to responsive design, every aspect of LumiNook is designed to be delightful and effortless across all devices.
*   **Technological Innovation:** We continuously explore and integrate cutting-edge technologies to enhance performance, security, and the overall platform capabilities.

LumiNook - AXKZYIK is more than just a platform; it's a testament to the boundless possibilities of digital creativity, illuminated by the power of community and cutting-edge technology. Join us in shaping the future of digital experiences!

---

## ✨ Key Features

LumiNook is packed with a rich set of features designed to provide an unparalleled experience for both creators and users. We've meticulously crafted each component to be robust, intuitive, and deeply integrated into the platform's core vision.

### 👥 Comprehensive User & Community Management

*   **Secure Authentication (Devise):** Robust user registration, login, password recovery, and multi-factor authentication (MFA) capabilities, ensuring secure access to accounts.
*   **Granular Authorization (Pundit):** Role-based access control, allowing precise permissions for users (e.g., standard user, verified creator, moderator, administrator) to manage their content and interact within the platform.
*   **Rich User Profiles:** Personalized profiles where users can showcase their curated collections, follow creators, track their activity, and customize their public presence. Features include customizable avatars, cover images, and biography sections.
*   **Creator Verification:** A streamlined process for creators to verify their identity, offering increased trust and visibility for their contributions.
*   **Following & Notifications:** Users can follow their favorite creators, collections, and tags, receiving real-time notifications (via Action Cable and Sidekiq for email/push) on new uploads, comments, and relevant activities.
*   **Direct Messaging (Action Cable):** Real-time, private chat functionality between users, facilitating collaboration, support, and community building.
*   **Interactive Commenting System:** A robust commenting system with markdown support, threading, likes, and mentions, fostering dynamic discussions around digital assets and collections.
*   **Community Forums/Discussions (Forem-inspired):** Dedicated spaces for broader community discussions, Q&A, and topic-specific conversations, encouraging knowledge sharing and deeper engagement.
*   **Advanced Moderation Tools:** A suite of tools for administrators and designated moderators to ensure community guidelines are upheld, including reporting mechanisms, content flagging, user suspension, and content review queues.

### 🖼️ Intuitive Digital Asset & Content Management

*   **Flexible Asset Uploads (Active Storage):** Seamlessly upload various digital asset types (images, videos, audio, 3D models, code snippets, etc.) with drag-and-drop functionality and progress indicators. Integrates with cloud storage providers (AWS S3, Google Cloud Storage).
*   **Automated Asset Processing (ImageMagick/FFmpeg via Active Storage):** Automatic thumbnail generation, image resizing, video transcoding, and metadata extraction upon upload, optimizing content for diverse viewing experiences.
*   **Rich Metadata & Tagging:** Comprehensive metadata fields for each asset (title, description, licensing, artist credits, dimensions, color palettes, etc.) and a flexible tagging system to categorize and enhance discoverability.
*   **Curated Collections:** Users and creators can group related assets into personalized or public collections, making it easy to organize, share, and showcase themes or projects.
*   **Asset Versioning (PaperTrail):** For certain asset types (e.g., design files, code), we offer version control, allowing creators to track changes and revert to previous iterations.
*   **Content Licensing Options:** Creators can specify various open-source or commercial licenses for their digital assets, providing clarity on usage rights.
*   **Embeddable Content:** Easy options to generate embed codes for assets or collections, allowing creators to share their work seamlessly on other platforms.

### 🔍 Powerful Discovery & Search

*   **Advanced Search (PgSearch with Elasticsearch integration):** A highly performant and flexible search engine allowing users to find content by keywords, tags, creators, categories, and specific metadata fields. Fuzzy matching, synonyms, and type-ahead suggestions enhance the search experience.
*   **Personalized Recommendation Engine:** Leverages user behavior, viewing history, likes, follows, and community trends to provide tailored content recommendations, powered by a custom recommendation algorithm.
*   **Trending & Featured Content:** Dynamically updated sections showcasing the most popular, newly trending, and editor-picked content, ensuring fresh and engaging discoveries.
*   **Category & Tag Browsing:** Intuitive hierarchical categories and a dynamic tag cloud allow users to explore content based on their interests.
*   **Algorithmic Curation Scores:** A unique "Luminance Score" for assets and collections, indicating their quality, popularity, and relevance within the community, aiding in content discovery and surfacing high-value items.

### 💰 Integrated Monetization & Marketplace Capabilities

*   **Digital Asset Sales (Stripe Integration):** A secure and seamless e-commerce system allowing creators to sell their digital assets (e.g., premium art, software licenses, exclusive content) directly on the platform. Supports various payment methods.
*   **Subscription Tiers (Stripe Subscriptions):** Creators can offer subscription-based access to exclusive content, behind-the-scenes updates, or premium support to their most dedicated fans.
*   **Creator Payouts:** Automated and secure payout system for creators, tracking earnings from sales and subscriptions, with options for various payout frequencies and methods.
*   **In-Platform Gifting/Tipping:** Users can support creators directly through a tipping mechanism or by gifting digital assets to others.
*   **Analytics for Creators:** Dashboards providing creators with insights into their content performance, sales, audience engagement, and follower growth.

### 🚀 Performance, Reliability & Security

*   **Comprehensive Caching (Rails.cache with Redis):** Extensive use of fragment, page, and object caching to ensure blazing-fast load times and reduce database load, improving overall responsiveness.
*   **Asynchronous Processing (Sidekiq with Redis):** Offloads heavy tasks like asset processing, email sending, notification delivery, and report generation to background jobs, ensuring a smooth foreground user experience.
*   **Optimized Database Queries:** Meticulously crafted ActiveRecord queries and careful indexing (PostgreSQL) to ensure database operations are efficient and scalable.
*   **Containerization Readiness (Docker):** The application is structured for easy containerization, facilitating consistent development environments and scalable deployments.
*   **Responsive & Adaptive Design:** A mobile-first approach utilizing modern CSS frameworks (e.g., Tailwind CSS) ensures a beautiful and functional experience across all devices and screen sizes.
*   **Robust Security Practices:** Adherence to OWASP top 10 security principles, including strong input validation, CSRF protection, secure cookie handling, regular dependency updates, and continuous security audits. All sensitive data is encrypted at rest and in transit.
*   **Detailed Logging & Monitoring:** Integration with logging and monitoring tools to track application performance, errors, and user activity, enabling proactive issue resolution.

---

## 🚀 Getting Started

To get LumiNook - AXKZYIK up and running on your local machine, follow these detailed instructions. This guide covers everything from prerequisites to starting the development server.

### Prerequisites

Before you begin, ensure you have the following software installed on your system:

*   **Ruby:** Version `3.2.2` or higher.
    *   We recommend using a Ruby version manager like `rbenv` or `RVM`.
    *   Verify with: `ruby -v`
*   **Rails:** Version `7.1.3` or higher.
    *   Verify with: `rails -v`
*   **PostgreSQL:** Version `14.x` or higher.
    *   This is our primary database. Ensure it's running.
    *   Verify with: `psql --version`
*   **Node.js:** Version `18.x` or higher (LTS recommended).
    *   Required for JavaScript runtime and asset compilation.
    *   Verify with: `node -v`
*   **Yarn:** Version `1.x` or higher.
    *   Used for managing JavaScript dependencies.
    *   Verify with: `yarn -v`
*   **ImageMagick:** Required for image processing with Active Storage.
    *   On macOS (Homebrew): `brew install imagemagick`
    *   On Debian/Ubuntu: `sudo apt-get install imagemagick`
    *   Verify with: `magick -version` (or `convert -version` on older versions)
*   **FFmpeg:** Required for video and audio processing with Active Storage.
    *   On macOS (Homebrew): `brew install ffmpeg`
    *   On Debian/Ubuntu: `sudo apt-get install ffmpeg`
    *   Verify with: `ffmpeg -version`

### Installation Steps

1.  **Clone the Repository:**
    First, clone the LumiNook - AXKZYIK repository to your local machine:

    ```bash
    git clone https://github.com/your-username/lumi-nook-axkzyik.git
    cd lumi-nook-axkzyik
    ```

2.  **Install Ruby Gems:**
    Install all the required Ruby gems defined in the `Gemfile`:

    ```bash
    bundle install
    ```

3.  **Database Setup:**
    LumiNook uses PostgreSQL. You'll need to create the database, run migrations, and seed it with initial data.

    *   **Create Database Configuration:**
        Copy the example database configuration file and edit it with your PostgreSQL credentials.

        ```bash
        cp config/database.yml.example config/database.yml
        # Open config/database.yml and update username/password if necessary
        ```

    *   **Create Databases:**
        ```bash
        rails db:create
        ```

    *   **Run Migrations:**
        Apply all pending database migrations to set up the schema.

        ```bash
        rails db:migrate
        ```

    *   **Seed Initial Data:**
        Populate the database with some essential initial data (e.g., admin users, default categories). This is crucial for a functional local environment.

        ```bash
        rails db:seed
        ```

4.  **Environment Variables:**
    LumiNook relies on several environment variables for API keys, secrets, and configuration.
    Copy the example environment file and fill in the necessary values. **Never commit your actual `.env` file to version control.**

    ```bash
    cp .env.example .env
    ```

    Open `.env` and configure at least the following:

    *   `SECRET_KEY_BASE`: Generated by `rails secret` (run in your terminal).
    *   `DEVISE_SECRET_KEY`: Generated by `rails secret`.
    *   `RAILS_MASTER_KEY`: Found in `config/master.key`.
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET`: For Active Storage (if using S3).
    *   `REDIS_URL`: URL for your Redis instance (e.g., `redis://localhost:6379/0`).
    *   `STRIPE_PUBLIC_KEY`, `STRIPE_SECRET_KEY`, `STRIPE_WEBHOOK_SECRET`: For payment processing.
    *   `MAILER_SENDER_EMAIL`, `MAILER_PASSWORD`, `MAILER_DOMAIN`: For email sending (e.g., SendGrid, Mailgun).

5.  **Install JavaScript Dependencies:**
    LumiNook uses Node.js and Yarn for managing frontend assets.

    ```bash
    yarn install
    ```

6.  **Precompile Assets (Optional, but good practice):**
    For production-like local testing, you might want to precompile assets:

    ```bash
    rails assets:precompile
    ```
    *Note: In development, `bin/dev` or `rails s` usually handles asset compilation on the fly.*

7.  **Start the Rails Server:**
    Once everything is set up, you can start the Rails development server:

    ```bash
    rails s
    ```
    The application will typically be available at `http://localhost:3000`.

8.  **Start Background Jobs (Sidekiq):**
    Many LumiNook features (asset processing, notifications, emails, data analytics) run in the background using Sidekiq. You'll need to start a Sidekiq worker process. Ensure your Redis server is running.

    ```bash
    bundle exec sidekiq -C config/sidekiq.yml
    ```
    *Note: For a full development environment, you might use a tool like `foreman` or `heroku local` to run `rails s` and `sidekiq` simultaneously.*

    You can usually access the Sidekiq Web UI at `http://localhost:3000/sidekiq` (if mounted in `config/routes.rb` and authenticated).

### Running Tests

To ensure everything is working correctly and to verify your development changes, run the test suite:

```bash
bundle exec rspec
```

We strive for high test coverage, so please ensure all tests pass before submitting any contributions.

### Deployment Considerations

While this README focuses on local development, LumiNook is designed with deployment in mind. Key considerations include:

*   **Containerization:** We recommend using Docker and Docker Compose for consistent development, testing, and production environments.
*   **Cloud Hosting:** Platforms like Heroku, AWS EC2, Google Cloud Run, or DigitalOcean are suitable for deploying Rails applications.
*   **Reverse Proxy:** Using Nginx or Apache as a reverse proxy in front of Puma (the Rails web server) for better performance, security, and static asset handling.
*   **Monitoring:** Integrate with services like New Relic, Datadog, or Sentry for application performance monitoring and error tracking.

---

## 🤝 Contributing

We warmly welcome and encourage contributions to LumiNook - AXKZYIK! Your ideas, bug reports, and code enhancements are invaluable in making this platform even better. This guide will help you understand our contribution process.

### Code of Conduct

To ensure a welcoming and inclusive environment for everyone, we kindly ask all contributors to read and adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).

### How to Contribute

We follow a standard Git Flow-inspired contribution model.

1.  **Fork the Repository:**
    Start by forking the `lumi-nook-axkzyik` repository on GitHub. This creates your own copy of the project.

2.  **Clone Your Fork:**
    Clone your forked repository to your local machine:

    ```bash
    git clone https://github.com/YOUR_GITHUB_USERNAME/lumi-nook-axkzyik.git
    cd lumi-nook-axkzyik
    ```

3.  **Add Upstream Remote:**
    Add the original repository as an "upstream" remote to stay synchronized with the latest changes:

    ```bash
    git remote add upstream https://github.com/your-username/lumi-nook-axkzyik.git
    ```

4.  **Create a New Branch:**
    Before making any changes, create a new branch for your feature or bug fix. Use descriptive branch names (e.g., `feature/add-dark-mode`, `bugfix/profile-page-error`).

    ```bash
    git checkout -b feature/your-awesome-feature-name develop
    ```
    *Note: We use `develop` as our main development branch, and `main` is reserved for stable releases.*

5.  **Make Your Changes:**
    Implement your feature, fix the bug, or make your improvements. Ensure your code adheres to our [Coding Standards](#coding-standards).

    *   **Write Tests:** For every new feature or bug fix, please add corresponding tests (RSpec) to ensure functionality and prevent regressions.
    *   **Update Documentation:** If your changes affect existing features or add new ones, update relevant documentation (e.g., README, inline comments).

6.  **Run Tests:**
    Before committing, run the test suite to ensure everything is still working as expected:

    ```bash
    bundle exec rspec
    ```
    All tests must pass.

7.  **Format Code (RuboCop):**
    Ensure your code adheres to our styling guidelines by running RuboCop:

    ```bash
    bundle exec rubocop -A
    ```
    This command will auto-correct most style issues. Address any remaining offenses manually.

8.  **Commit Your Changes:**
    Commit your changes with clear, concise, and descriptive commit messages. A good commit message explains *what* was changed and *why*.

    ```bash
    git commit -m "feat: Add dark mode toggle to user settings"
    git commit -m "fix: Resolve N+1 query issue on user profile page"
    ```
    *Refer to Conventional Commits for guidance on commit message prefixes.*

9.  **Push to Your Fork:**
    Push your local branch to your forked repository on GitHub:

    ```bash
    git push origin feature/your-awesome-feature-name
    ```

10. **Create a Pull Request (PR):**
    Go to your forked repository on GitHub and click the "Compare & pull request" button.
    *   **Target Branch:** Ensure your PR is targeting the `develop` branch of the *original* `lumi-nook-axkzyik` repository.
    *   **Detailed Description:** Provide a clear title and a detailed description of your changes in the PR body. Explain the problem your PR solves, how it solves it, and any potential side effects. Include screenshots or GIFs if applicable.
    *   **Refer Issues:** Link to any relevant issues (e.g., `Fixes #123`, `Closes #456`).

### Reporting Bugs & Feature Requests

*   **Bugs:** If you find a bug, please open an issue on GitHub.
    *   Provide a clear, concise title.
    *   Describe the exact steps to reproduce the bug.
    *   Include expected vs. actual behavior.
    *   Specify your environment (OS, browser, Ruby/Rails versions).
    *   Attach screenshots or console logs if helpful.
*   **Feature Requests:** We'd love to hear your ideas for new features!
    *   Open an issue with a descriptive title.
    *   Clearly explain the proposed feature and its benefits.
    *   Describe potential use cases.
    *   Explain why you think it would be a valuable addition to LumiNook.

### Development Workflow & Guidelines

*   **Branching Strategy:** We use a `develop` branch for ongoing development and a `main` branch for stable releases. All feature branches should branch off `develop` and merge back into `develop`.
*   **Code Review:** All pull requests will be reviewed by the core team. Be open to feedback and be prepared to make revisions.
*   **Atomic Commits:** Try to keep your commits small and focused on a single logical change. This makes code reviews easier.
*   **Security First:** Always consider security implications in your code. Sanitize inputs, escape outputs, and avoid common vulnerabilities.
*   **Performance:** Strive to write performant code, especially for database queries and background jobs.

---

## 📄 License

LumiNook - AXKZYIK is open-source software released under the **MIT License**.

You are free to use, modify, and distribute this software under the terms of the MIT License. A copy of the license is included in this repository: [LICENSE.md](LICENSE.md).

---

## 🙏 Acknowledgements

We extend our sincere gratitude to:

*   The entire Ruby on Rails community for building and maintaining such an incredible framework.
*   The creators of all the open-source gems and tools that power LumiNook.
*   Our early contributors and testers for their invaluable feedback and dedication.
*   The artists and creators who continue to inspire us with their digital brilliance.

Thank you for being a part of the LumiNook - AXKZYIK journey! May your digital explorations be ever illuminated. 💡