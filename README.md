# climate-challenge-week0
This repository sets up the development environment and CI pipeline for the Climate Challenge of KAIM.

- Environment Setup
1. Cloning the repository
git clone https://github.com/YOUR-USERNAME/climate-challenge-week0.git
cd climate-challenge-week0
2. Creating a virtual environment
python -m venv venv
3. Activate the environment
venv\Scripts\activate
 Project Structure
├── src/           
├── notebooks/     
├── tests/          
├── scripts/     
├── .github/       
├── .vscode/     

Continuous Integration: GitHub Actions runs automatically on push to the main branch to:
- Install dependencies
- Check Python version

Now we have configured the environment, added CI pipeline, initialized project structure
