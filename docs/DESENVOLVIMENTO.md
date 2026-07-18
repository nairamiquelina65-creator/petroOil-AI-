# 🛠️ Guia de Desenvolvimento - PetroOil AI

## Configuração do Ambiente de Desenvolvimento

### 1. Setup Inicial

```bash
# Clone o repositório
git clone https://github.com/nairamiquelina65-creator/petroOil-AI-.git
cd petroOil-AI-

# Instale as dependências com Docker
docker-compose up -d

# Ou manualmente (veja INSTALACAO.md)
```

### 2. Estrutura de Branches

```
main (produção - stable)
├── develop (desenvolvimento)
│   ├── feature/nome-da-feature
│   ├── bugfix/nome-do-bug
│   └── hotfix/nome-do-hotfix
```

### 3. Workflow de Desenvolvimento

#### Criar nova feature:
```bash
# Atualizar develop
git checkout develop
git pull origin develop

# Criar nova branch
git checkout -b feature/sua-feature

# Fazer mudanças e commit
git add .
git commit -m "feat: descrição da feature"

# Push para remoto
git push origin feature/sua-feature

# Abrir Pull Request no GitHub
```

## Estrutura de Pastas

### Backend (`backend/`)

```
backend/
├── app/
│   ├── __init__.py
│   ├── main.py                 # Entrada da aplicação
│   ├── config.py               # Configurações
│   ├── api/
│   │   ├── __init__.py
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   ├── auth.py         # Autenticação
│   │   │   ├── users.py        # Usuários
│   │   │   ├── courses.py      # Cursos
│   │   │   ├── quizzes.py      # Quizzes
│   │   │   ├── simulations.py  # Simulações
│   │   │   └── ai_mentor.py    # IA Mentor
│   │   └── dependencies.py     # Injeção de dependências
│   ├── models/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── course.py
│   │   ├── quiz.py
│   │   ├── simulation.py
│   │   └── certificate.py
│   ├── schemas/
│   │   ├── __init__.py
│   │   ├── user.py
│   │   ├── course.py
│   │   └── quiz.py
│   ├── services/
│   │   ├── __init__.py
│   │   ├── user_service.py
│   │   ├── auth_service.py
│   │   ├── course_service.py
│   │   ├── ai_service.py       # Integração com Google AI
│   │   ├── simulation_service.py
│   │   └── notification_service.py
│   ├── db/
│   │   ├── __init__.py
│   │   ├── base.py             # Base de dados
│   │   ├── session.py
│   │   └── migrations/
│   ├── utils/
│   │   ├── __init__.py
│   │   ├── security.py         # Hash de senhas, JWT
│   │   ├── validators.py
│   │   └── constants.py
│   └── ai/
│       ├── __init__.py
│       ├── gemini_client.py    # Cliente Google AI
│       ├── prompts.py          # Templates de prompts
│       └── adapters.py         # Adaptação de respostas
├── tests/
│   ├── __init__.py
│   ├── test_auth.py
│   ├── test_courses.py
│   └── test_ai_mentor.py
├── requirements.txt
├── Dockerfile
└── .dockerignore
```

### Frontend (`frontend/`)

```
frontend/
├── public/
│   ├── index.html
│   ├── favicon.ico
│   └── manifest.json
├── src/
│   ├── index.js
│   ├── App.js
│   ├── components/
│   │   ├── common/
│   │   │   ├── Header.jsx
│   │   │   ├── Sidebar.jsx
│   │   │   └── Footer.jsx
│   │   ├── auth/
│   │   │   ├── LoginForm.jsx
│   │   │   └── RegisterForm.jsx
│   │   ├── courses/
│   │   │   ├── CourseList.jsx
│   │   │   ├── CourseDetail.jsx
│   │   │   └── CourseCard.jsx
│   │   ├── quizzes/
│   │   │   ├── QuizContainer.jsx
│   │   │   └── QuestionCard.jsx
│   │   └── 3d/
│   │       └── Globe3D.jsx
│   ├── pages/
│   │   ├── Home.jsx
│   │   ├── Dashboard.jsx
│   │   ├── Courses.jsx
│   │   ├── Quiz.jsx
│   │   └── Profile.jsx
│   ├── services/
│   │   ├── api.js             # Axios config
│   │   ├── auth.js
│   │   ├── courses.js
│   │   └── ai.js
│   ├── store/
│   │   ├── index.js           # Redux store
│   │   ├── slices/
│   │   │   ├── authSlice.js
│   │   │   ├── coursesSlice.js
│   │   │   └── userSlice.js
│   │   └── thunks/
│   ├── hooks/
│   │   ├── useAuth.js
│   │   └── useCourses.js
│   ├── utils/
│   │   ├── constants.js
│   │   └── helpers.js
│   ├── styles/
│   │   ├── index.css
│   │   └── tailwind.css
│   └── App.css
├── package.json
├── Dockerfile.dev
└── .dockerignore
```

## Guias de Codificação

### Backend (Python/FastAPI)

#### Exemplo de Route:
```python
# backend/app/api/routes/courses.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from app.schemas import CourseCreate, CourseResponse
from app.services.course_service import CourseService
from app.db.session import get_db

router = APIRouter(prefix="/courses", tags=["courses"])

@router.get("/", response_model=list[CourseResponse])
async def get_courses(db: Session = Depends(get_db)):
    """Listar todos os cursos"""
    service = CourseService(db)
    return service.get_all()

@router.post("/", response_model=CourseResponse)
async def create_course(course: CourseCreate, db: Session = Depends(get_db)):
    """Criar novo curso"""
    service = CourseService(db)
    return service.create(course)
```

#### Exemplo de Service:
```python
# backend/app/services/ai_service.py
from app.ai.gemini_client import GeminiClient
from app.ai.prompts import MENTOR_PROMPT

class AIService:
    def __init__(self):
        self.client = GeminiClient()
    
    async def get_mentor_response(self, user_message: str, context: dict):
        """Obter resposta do mentor IA"""
        prompt = MENTOR_PROMPT.format(
            context=context,
            user_message=user_message
        )
        response = await self.client.generate(prompt)
        return response
```

### Frontend (React)

#### Exemplo de Componente:
```jsx
// frontend/src/components/courses/CourseList.jsx
import React, { useEffect } from 'react';
import { useDispatch, useSelector } from 'react-redux';
import { fetchCourses } from '../../store/slices/coursesSlice';
import CourseCard from './CourseCard';

export default function CourseList() {
  const dispatch = useDispatch();
  const { courses, loading } = useSelector(state => state.courses);

  useEffect(() => {
    dispatch(fetchCourses());
  }, [dispatch]);

  if (loading) return <div>Carregando...</div>;

  return (
    <div className="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
      {courses.map(course => (
        <CourseCard key={course.id} course={course} />
      ))}
    </div>
  );
}
```

#### Exemplo de Redux Slice:
```javascript
// frontend/src/store/slices/coursesSlice.js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import * as courseAPI from '../../services/courses';

export const fetchCourses = createAsyncThunk(
  'courses/fetchCourses',
  async () => {
    return await courseAPI.getCourses();
  }
);

const coursesSlice = createSlice({
  name: 'courses',
  initialState: {
    courses: [],
    loading: false,
    error: null
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchCourses.pending, (state) => {
        state.loading = true;
      })
      .addCase(fetchCourses.fulfilled, (state, action) => {
        state.loading = false;
        state.courses = action.payload;
      })
      .addCase(fetchCourses.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});

export default coursesSlice.reducer;
```

## Padrões de Commit

Seguir a convenção de Conventional Commits:

```
<type>(<scope>): <subject>

<body>

<footer>
```

### Tipos:
- `feat:` Nova funcionalidade
- `fix:` Correção de bug
- `docs:` Mudanças em documentação
- `style:` Mudanças que não afetam o código (formatting, etc)
- `refactor:` Refatoração de código
- `perf:` Melhorias de performance
- `test:` Adição ou modificação de testes
- `chore:` Mudanças em build, dependências, etc

### Exemplos:
```
feat(auth): adicionar autenticação JWT
fix(quiz): corrigir cálculo de pontuação
docs(readme): atualizar instruções de instalação
```

## Testes

### Backend
```bash
# Executar todos os testes
pytest

# Com cobertura
pytest --cov=app

# Teste específico
pytest tests/test_auth.py -v
```

### Frontend
```bash
# Executar testes
npm test

# Com cobertura
npm test -- --coverage
```

## Linting & Formatting

### Backend
```bash
# Lint com flake8
flake8 app/

# Format com black
black app/

# Type checking
mypy app/
```

### Frontend
```bash
# Lint com ESLint
npm run lint

# Format com Prettier
npm run format
```

## Variáveis de Ambiente

Criar arquivo `.env` na raiz do projeto:

```env
# Backend
GOOGLE_AI_API_KEY=your_key
DATABASE_URL=postgresql://user:pass@localhost/db
REDIS_URL=redis://localhost:6379
SECRET_KEY=your_secret_key

# Frontend
REACT_APP_API_URL=http://localhost:8000
REACT_APP_VERSION=1.0.0
```

## Deploy

### Deploy no Google Cloud Run

```bash
# Build da imagem
docker build -t petrooil-ai ./backend

# Tag para Registry
docker tag petrooil-ai gcr.io/YOUR_PROJECT/petrooil-ai

# Push para registry
docker push gcr.io/YOUR_PROJECT/petrooil-ai

# Deploy
gcloud run deploy petrooil-ai \
  --image gcr.io/YOUR_PROJECT/petrooil-ai \
  --platform managed \
  --region us-west1
```

## Debugging

### Backend
```python
# Adicionar breakpoint
import pdb; pdb.set_trace()

# Ou usar debugger do VSCode
# .vscode/launch.json configurado
```

### Frontend
```javascript
// Usar React DevTools
// Chrome DevTools
console.log(variable)

// Debugger
debugger;
```

## Recursos Úteis

- [FastAPI Docs](https://fastapi.tiangolo.com/)
- [React Documentation](https://react.dev/)
- [Redux Toolkit](https://redux-toolkit.js.org/)
- [PostgreSQL Docs](https://www.postgresql.org/docs/)
- [Google AI Studio](https://aistudio.google.com/)

---

**Happy Coding!** 💻
