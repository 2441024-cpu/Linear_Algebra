import streamlit as st
import numpy as np
import matplotlib.pyplot as plt
from mpl_toolkits.mplot3d import Axes3D

# --- 페이지 설정 ---
st.set_page_config(
    page_title="선형대수학 시각화",
    layout="wide"
)

# --- 2D 시각화 함수 ---
def visualize_2d():
    st.title("📐 2차원 행렬 및 선형 변환 시각화")
    st.markdown("2x2 행렬을 입력하여 기본 벡터 $\\mathbf{i}=(1,0)$와 $\\mathbf{j}=(0,1)$의 변환을 확인하고 벡터 공간의 변화를 시각화합니다.")

    # 1. 행렬 입력 위젯
    st.sidebar.header("2x2 변환 행렬 입력")
    try:
        a = st.sidebar.number_input("A[0, 0]", value=1.0, step=0.1)
        b = st.sidebar.number_input("A[0, 1]", value=0.0, step=0.1)
        c = st.sidebar.number_input("A[1, 0]", value=0.0, step=0.1)
        d = st.sidebar.number_input("A[1, 1]", value=1.0, step=0.1)
        matrix = np.array([[a, b], [c, d]])
    except ValueError:
        st.error("숫자를 입력해 주세요.")
        matrix = np.array([[1.0, 0.0], [0.0, 1.0]])

    st.subheader("변환 행렬 $A$")
    st.code(f"""
        [[{matrix[0, 0]:.2f}, {matrix[0, 1]:.2f}],
         [{matrix[1, 0]:.2f}, {matrix[1, 1]:.2f}]]
    """)
    
    # 2. 벡터 공간 시각화 (2D)
    st.header("1. 벡터 공간의 변환")
    col1, col2 = st.columns(2)

    # 초기 그리드 및 기본 벡터
    x = np.linspace(-3, 3, 10)
    y = np.linspace(-3, 3, 10)
    xx, yy = np.meshgrid(x, y)
    grid = np.vstack([xx.ravel(), yy.ravel()])
    i_hat = np.array([1, 0])
    j_hat = np.array([0, 1])

    with col1:
        st.subheader("초기 벡터 공간 (변환 전)")
        fig, ax = plt.subplots(figsize=(5, 5))
        ax.scatter(grid[0], grid[1], s=1, color='lightgray')
        ax.quiver(0, 0, i_hat[0], i_hat[1], angles='xy', scale_units='xy', scale=1, color='red', label='î (1, 0)')
        ax.quiver(0, 0, j_hat[0], j_hat[1], angles='xy', scale_units='xy', scale=1, color='blue', label='ĵ (0, 1)')
        ax.set_xlim([-5, 5])
        ax.set_ylim([-5, 5])
        ax.axhline(0, color='black', linewidth=0.5)
        ax.axvline(0, color='black', linewidth=0.5)
        ax.set_aspect('equal', adjustable='box')
        ax.set_xlabel('x축')
        ax.set_ylabel('y축')
        ax.legend()
        st.pyplot(fig)

    # 변환된 그리드 및 기본 벡터
    transformed_grid = matrix @ grid
    transformed_i_hat = matrix @ i_hat
    transformed_j_hat = matrix @ j_hat

    with col2:
        st.subheader("변환 후 벡터 공간 ($A \\mathbf{x}$)")
        fig, ax = plt.subplots(figsize=(5, 5))
        ax.scatter(transformed_grid[0], transformed_grid[1], s=1, color='lightgray')
        ax.quiver(0, 0, transformed_i_hat[0], transformed_i_hat[1], angles='xy', scale_units='xy', scale=1, color='red', label='î 변환')
        ax.quiver(0, 0, transformed_j_hat[0], transformed_j_hat[1], angles='xy', scale_units='xy', scale=1, color='blue', label='ĵ 변환')
        ax.set_xlim([-5, 5])
        ax.set_ylim([-5, 5])
        ax.axhline(0, color='black', linewidth=0.5)
        ax.axvline(0, color='black', linewidth=0.5)
        ax.set_aspect('equal', adjustable='box')
        ax.set_xlabel('x축')
        ax.set_ylabel('y축')
        ax.legend()
        st.pyplot(fig)

    # 3. 선형 변환 시각화 (특정 벡터 변환)
    st.markdown("---")
    st.header("2. 특정 벡터의 선형 변환 시각화")

    v_x = st.slider("입력 벡터 $\\mathbf{v} = (v_x, v_y)$의 $v_x$", -3.0, 3.0, 1.0, 0.1)
    v_y = st.slider("입력 벡터 $\\mathbf{v} = (v_x, v_y)$의 $v_y$", -3.0, 3.0, 2.0, 0.1)
    
    v = np.array([v_x, v_y])
    v_transformed = matrix @ v

    st.write(f"입력 벡터 $\\mathbf{{v}}$: $({v[0]:.2f}, {v[1]:.2f})$")
    st.write(f"변환된 벡터 $A\\mathbf{{v}}$: $({v_transformed[0]:.2f}, {v_transformed[1]:.2f})$")

    fig, ax = plt.subplots(figsize=(6, 6))
    
    # 원본 벡터 v
    ax.quiver(0, 0, v[0], v[1], angles='xy', scale_units='xy', scale=1, color='green', linewidth=1.5, label='Original $\\mathbf{v}$')
    # 변환된 벡터 Av
    ax.quiver(0, 0, v_transformed[0], v_transformed[1], angles='xy', scale_units='xy', scale=1, color='purple', linewidth=1.5, linestyle='--', label='Transformed $A\\mathbf{v}$')

    # 시각적 설정
    max_val = max(np.abs(v).max(), np.abs(v_transformed).max()) + 1
    ax.set_xlim([-max_val, max_val])
    ax.set_ylim([-max_val, max_val])
    ax.axhline(0, color='black', linewidth=0.5)
    ax.axvline(0, color='black', linewidth=0.5)
    ax.grid(True, linestyle='--', alpha=0.6)
    ax.set_aspect('equal', adjustable='box')
    ax.set_title("벡터 $\\mathbf{v}$의 선형 변환")
    ax.legend()
    st.pyplot(fig)

# --- 3D 시각화 함수 ---
def visualize_3d():
    st.title("🧊 3차원 행렬 및 선형 변환 시각화")
    st.markdown("3x3 행렬을 입력하여 기본 벡터 $\\mathbf{i}=(1,0,0)$, $\\mathbf{j}=(0,1,0)$, $\\mathbf{k}=(0,0,1)$의 변환을 확인합니다.")

    # 1. 행렬 입력 위젯
    st.sidebar.header("3x3 변환 행렬 입력")
    # Streamlit은 3차원 입력을 9개의 개별 숫자로 받아야 합니다.
    try:
        a11 = st.sidebar.number_input("A[0, 0]", value=1.0, step=0.1, key="3d_a11")
        a12 = st.sidebar.number_input("A[0, 1]", value=0.0, step=0.1, key="3d_a12")
        a13 = st.sidebar.number_input("A[0, 2]", value=0.0, step=0.1, key="3d_a13")
        
        a21 = st.sidebar.number_input("A[1, 0]", value=0.0, step=0.1, key="3d_a21")
        a22 = st.sidebar.number_input("A[1, 1]", value=1.0, step=0.1, key="3d_a22")
        a23 = st.sidebar.number_input("A[1, 2]", value=0.0, step=0.1, key="3d_a23")
        
        a31 = st.sidebar.number_input("A[2, 0]", value=0.0, step=0.1, key="3d_a31")
        a32 = st.sidebar.number_input("A[2, 1]", value=0.0, step=0.1, key="3d_a32")
        a33 = st.sidebar.number_input("A[2, 2]", value=1.0, step=0.1, key="3d_a33")
        
        matrix_3d = np.array([
            [a11, a12, a13],
            [a21, a22, a23],
            [a31, a32, a33]
        ])
    except ValueError:
        st.error("숫자를 입력해 주세요.")
        matrix_3d = np.eye(3) # 단위 행렬

    st.subheader("변환 행렬 $A$")
    st.code(f"""
        [[{matrix_3d[0, 0]:.2f}, {matrix_3d[0, 1]:.2f}, {matrix_3d[0, 2]:.2f}],
         [{matrix_3d[1, 0]:.2f}, {matrix_3d[1, 1]:.2f}, {matrix_3d[1, 2]:.2f}],
         [{matrix_3d[2, 0]:.2f}, {matrix_3d[2, 1]:.2f}, {matrix_3d[2, 2]:.2f}]]
    """)
    
    # 2. 벡터 공간 시각화 (3D)
    st.header("1. 벡터 공간의 변환 (3D)")
    col1, col2 = st.columns(2)
    
    # 3D 기본 벡터
    i_hat_3d = np.array([1, 0, 0])
    j_hat_3d = np.array([0, 1, 0])
    k_hat_3d = np.array([0, 0, 1])
    
    # 변환된 기본 벡터
    t_i = matrix_3d @ i_hat_3d
    t_j = matrix_3d @ j_hat_3d
    t_k = matrix_3d @ k_hat_3d

    # 3D 시각화 함수
    def plot_3d_vectors(ax, i, j, k, title):
        ax.quiver(0, 0, 0, i[0], i[1], i[2], color='red', arrow_length_ratio=0.1, label='î')
        ax.quiver(0, 0, 0, j[0], j[1], j[2], color='blue', arrow_length_ratio=0.1, label='ĵ')
        ax.quiver(0, 0, 0, k[0], k[1], k[2], color='green', arrow_length_ratio=0.1, label='k̂')
        
        # 축 설정
        limit = 3  # 시각화 범위
        ax.set_xlim([-limit, limit])
        ax.set_ylim([-limit, limit])
        ax.set_zlim([-limit, limit])
        ax.set_xlabel('X축')
        ax.set_ylabel('Y축')
        ax.set_zlabel('Z축')
        ax.set_title(title)
        ax.view_init(elev=20, azim=45) # 시야각 조절

    with col1:
        st.subheader("초기 벡터 공간 (변환 전)")
        fig = plt.figure(figsize=(6, 6))
        ax = fig.add_subplot(111, projection='3d')
        plot_3d_vectors(ax, i_hat_3d, j_hat_3d, k_hat_3d, "변환 전 기본 벡터")
        st.pyplot(fig)

    with col2:
        st.subheader("변환 후 벡터 공간 ($A \\mathbf{x}$)")
        fig = plt.figure(figsize=(6, 6))
        ax = fig.add_subplot(111, projection='3d')
        plot_3d_vectors(ax, t_i, t_j, t_k, "변환 후 기본 벡터")
        st.pyplot(fig)

    # 3. 선형 변환 시각화 (특정 벡터 변환)
    st.markdown("---")
    st.header("2. 특정 벡터의 선형 변환 시각화 (3D)")

    v_x_3d = st.slider("입력 벡터 $\\mathbf{v} = (v_x, v_y, v_z)$의 $v_x$", -3.0, 3.0, 1.0, 0.1, key="v3d_x")
    v_y_3d = st.slider("입력 벡터 $\\mathbf{v} = (v_x, v_y, v_z)$의 $v_y$", -3.0, 3.0, 1.0, 0.1, key="v3d_y")
    v_z_3d = st.slider("입력 벡터 $\\mathbf{v} = (v_x, v_y, v_z)$의 $v_z$", -3.0, 3.0, 1.0, 0.1, key="v3d_z")
    
    v_3d = np.array([v_x_3d, v_y_3d, v_z_3d])
    v_transformed_3d = matrix_3d @ v_3d

    st.write(f"입력 벡터 $\\mathbf{{v}}$: $({v_3d[0]:.2f}, {v_3d[1]:.2f}, {v_3d[2]:.2f})$")
    st.write(f"변환된 벡터 $A\\mathbf{{v}}$: $({v_transformed_3d[0]:.2f}, {v_transformed_3d[1]:.2f}, {v_transformed_3d[2]:.2f})$")

    fig = plt.figure(figsize=(8, 8))
    ax = fig.add_subplot(111, projection='3d')
    
    # 원본 벡터 v
    ax.quiver(0, 0, 0, v_3d[0], v_3d[1], v_3d[2], color='orange', arrow_length_ratio=0.1, linewidth=2, label='Original $\\mathbf{v}$')
    # 변환된 벡터 Av
    ax.quiver(0, 0, 0, v_transformed_3d[0], v_transformed_3d[1], v_transformed_3d[2], color='lime', arrow_length_ratio=0.1, linewidth=2, linestyle='--', label='Transformed $A\\mathbf{v}$')

    # 시각적 설정
    max_val = max(np.abs(v_3d).max(), np.abs(v_transformed_3d).max()) + 1
    limit = max(max_val, 3) 
    ax.set_xlim([-limit, limit])
    ax.set_ylim([-limit, limit])
    ax.set_zlim([-limit, limit])
    ax.set_xlabel('X축')
    ax.set_ylabel('Y축')
    ax.set_zlabel('Z축')
    ax.set_title("3차원 벡터 $\\mathbf{v}$의 선형 변환")
    ax.view_init(elev=20, azim=45) 
    ax.legend()
    st.pyplot(fig)


# --- 메인 앱 로직 (페이지 분리) ---
page = st.sidebar.radio("페이지 선택", ["2차원 시각화", "3차원 시각화"])

if page == "2차원 시각화":
    visualize_2d()
elif page == "3차원 시각화":
    visualize_3d()
    
