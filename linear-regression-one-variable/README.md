# Linear Regression with One Variable – From Scratch

This repository implements **single-variable linear regression** from scratch, as a learning exercise for:

- Hypothesis representation
- Cost function (MSE)
- Intuition of the cost function (contours & 3D surface)
- Gradient descent algorithm
- Visualizing gradient descent on the cost surface
- Comparing hand-written implementation with scikit-learn

---

## 📂 Project Structure

```text
src/
  linear_regression.py      # Model, cost function, gradient descent
  visualize_cost.py         # Plot cost surface and gradient descent path
data/
  salary_data.csv           # Example dataset from Kaggle
notebooks/
  01_linear_regression_one_variable.ipynb
plots/
  cost_surface.png
  gradient_descent_path.png
tests/
  test_linear_regression.py
Getting Started
# 1. Create & activate virtual environment (optional but recommended)
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 2. Install dependencies
pip install -r requirements.txt

# 3. Run the main script
python src/linear_regression.py

🧠 What This Project Demonstrates

Model Representation

ℎ
𝜃
(
𝑥
)
=
𝜃
0
+
𝜃
1
𝑥
h
θ
	​

(x)=θ
0
	​

+θ
1
	​

x

Cost Function

𝐽
(
𝜃
0
,
𝜃
1
)
=
1
2
𝑚
∑
𝑖
=
1
𝑚
(
ℎ
𝜃
(
𝑥
(
𝑖
)
)
−
𝑦
(
𝑖
)
)
2
J(θ
0
	​

,θ
1
	​

)=
2m
1
	​

i=1
∑
m
	​

(h
θ
	​

(x
(i)
)−y
(i)
)
2

Gradient Descent

𝜃
𝑗
:
=
𝜃
𝑗
−
𝛼
∂
∂
𝜃
𝑗
𝐽
(
𝜃
0
,
𝜃
1
)
θ
j
	​

:=θ
j
	​

−α
∂θ
j
	​

∂
	​

J(θ
0
	​

,θ
1
	​

)

Visualization

3D surface of the cost function

Contour plot with gradient descent path

Data points with fitted regression line

📈 Example Results

Example plots are saved in the plots/ directory:

cost_surface.png

gradient_descent_path.png

📝 License

MIT License – feel free to use this project for learning and experimentation.