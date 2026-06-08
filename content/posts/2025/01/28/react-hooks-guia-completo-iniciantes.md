---
title: React Hooks - Guia Completo Para Iniciantes
dateStarted: "2025-01-21T13:45:00-03:00"
date: "2025-01-28T09:15:00-03:00"
slug: react-hooks-guia-completo-iniciantes
tags:
  - react
  - javascript
  - frontend
  - tutorial
draft: false
---

# React Hooks - Guia Completo Para Iniciantes

React Hooks revolucionaram a forma como escrevemos componentes React. Aprenda os hooks essenciais e como usá-los corretamente.

## O Que São Hooks?

Hooks são funções que permitem você "conectar" recursos do React em componentes funcionais. Eles foram introduzidos no React 16.8 e mudaram o desenvolvimento React para sempre.

## Por Que Usar Hooks?

- Lógica reutilizável entre componentes
- Melhor organização de código
- Sem necessidade de componentes de classe
- Mais fácil de testar

## useState - Gerenciando Estado

O hook mais utilizado. Permite adicionar estado a componentes funcionais.

```javascript
import { useState } from 'react';

function Contador() {
  const [contador, setContador] = useState(0);
  
  return (
    <div>
      <p>Você clicou {contador} vezes</p>
      <button onClick={() => setContador(contador + 1)}>
        Clique aqui
      </button>
    </div>
  );
}
```

### Estrutura Básica

```javascript
const [estado, setEstado] = useState(valorInicial);
```

## useEffect - Efeitos Colaterais

Permite executar efeitos quando o componente monta ou quando dependências mudam.

```javascript
import { useState, useEffect } from 'react';

function ExemploEfeito() {
  const [dados, setDados] = useState(null);
  
  useEffect(() => {
    console.log('Componente montou!');
    
    // Buscar dados
    fetch('/api/dados')
      .then(r => r.json())
      .then(data => setDados(data));
    
    // Cleanup function (opcional)
    return () => {
      console.log('Componente desmontou!');
    };
  }, []); // Array de dependências vazio = executa uma vez
  
  return <div>{dados ? 'Dados carregados' : 'Carregando...'}</div>;
}
```

### Array de Dependências

- `[]` - Executa uma vez ao montar
- `[variavel]` - Executa quando `variavel` muda
- Vazio ou ausente - Executa após cada render

## useContext - Compartilhando Estado

Para compartilhar estado entre componentes sem prop drilling.

```javascript
import { createContext, useContext, useState } from 'react';

const TemaContext = createContext();

export function ProvedorTema({ children }) {
  const [tema, setTema] = useState('claro');
  
  return (
    <TemaContext.Provider value={{ tema, setTema }}>
      {children}
    </TemaContext.Provider>
  );
}

function ComponenteQueUsaTema() {
  const { tema, setTema } = useContext(TemaContext);
  
  return (
    <button onClick={() => setTema(tema === 'claro' ? 'escuro' : 'claro')}>
      Tema atual: {tema}
    </button>
  );
}
```

## useReducer - Estado Complexo

Para gerenciar estado complexo com múltiplas ações.

```javascript
import { useReducer } from 'react';

function redutor(estado, acao) {
  switch (acao.tipo) {
    case 'INCREMENTAR':
      return { contador: estado.contador + 1 };
    case 'DECREMENTAR':
      return { contador: estado.contador - 1 };
    case 'RESETAR':
      return { contador: 0 };
    default:
      return estado;
  }
}

function Contador() {
  const [estado, dispatch] = useReducer(redutor, { contador: 0 });
  
  return (
    <div>
      <p>Valor: {estado.contador}</p>
      <button onClick={() => dispatch({ tipo: 'INCREMENTAR' })}>
        +
      </button>
      <button onClick={() => dispatch({ tipo: 'DECREMENTAR' })}>
        -
      </button>
    </div>
  );
}
```

## useCallback - Otimizando Callbacks

Evita recriação desnecessária de funções.

```javascript
import { useCallback, useState } from 'react';

function ListaComBusca() {
  const [busca, setBusca] = useState('');
  
  // Função não será recriada toda renderização
  const handleBusca = useCallback((e) => {
    setBusca(e.target.value);
  }, []);
  
  return <input onChange={handleBusca} />;
}
```

## useMemo - Otimizando Cálculos

Para memoizar valores caros computacionalmente.

```javascript
import { useMemo, useState } from 'react';

function Exemplo() {
  const [numero, setNumero] = useState(1);
  
  const resultado = useMemo(() => {
    // Cálculo pesado que só executa quando 'numero' muda
    return numero * numero;
  }, [numero]);
  
  return <p>Resultado: {resultado}</p>;
}
```

## Boas Práticas

1. **Nomes descritivos** - Use nomes claros para seus hooks customizados
2. **Apenas no nível superior** - Nunca use hooks dentro de loops ou condições
3. **Use o ESLint plugin** - `eslint-plugin-react-hooks`
4. **Crie hooks customizados** - Reutilize lógica complexa

## Exemplo: Hook Customizado

```javascript
function useFetch(url) {
  const [dados, setDados] = useState(null);
  const [erro, setErro] = useState(null);
  const [carregando, setCarregando] = useState(true);
  
  useEffect(() => {
    fetch(url)
      .then(r => r.json())
      .then(data => {
        setDados(data);
        setCarregando(false);
      })
      .catch(err => {
        setErro(err);
        setCarregando(false);
      });
  }, [url]);
  
  return { dados, erro, carregando };
}

// Uso
function App() {
  const { dados, erro, carregando } = useFetch('/api/usuarios');
  
  if (carregando) return <p>Carregando...</p>;
  if (erro) return <p>Erro: {erro.message}</p>;
  
  return <div>{/* Renderizar dados */}</div>;
}
```

---

React Hooks abrem infinitas possibilidades! Comece a praticá-los hoje! ⚛️

Qual hook você usa com mais frequência?
