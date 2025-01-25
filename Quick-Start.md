# Quick Start
1. Clone the Repository:
      `git clone git@github.com:ravenanhq/admina.git`
      `cd admina`
2. Install Dependencies:
       `pnpm install`
3. Configure Environment Variables:
       * Rename a .env.example file to .env.
       * Add required environment variables (e.g., NextAuth secret, NextAuth url).
4. Run the Development Server:
       `pnpm run dev`
       * Open http://localhost:3000 to view the dashboard.
5. Build for Production:
       `pnpm build`
       `pnpm start`
6. Lint the Code:
       `pnpm lint`

## Troubleshooting
     *  Issue: Command not found: pnpm
            **Solution:** Ensure pnpm is installed globally:
      `npm install -g pnpm`
      * Issue: Module not found errors during build
           **Solution:** Delete node_modules and reinstall dependencies:
          `rm -rf node_modules`
          `pnpm install`
    • Issue: Port 3000 already in use
         Solution: Kill the process using port 3000:
          `lsof -i :3000`
          `kill -9 <PID>`
