<script setup lang="ts">
import { ref } from 'vue';
import type Funcionario from './models/Funcionario';

const funcionario = ref({} as Funcionario)
const fEdicao = ref({} as Funcionario)

const lista = ref([] as Funcionario[])

const ordem = ref('N')

function editar(fun: Funcionario) {
    fEdicao.value = fun
    funcionario.value = {...fun}
}

function salvar() {
    if (validacao()) {
        if (fEdicao.value.nome) {
            const index = lista.value.indexOf(fEdicao.value);
            if (index > -1) {
                lista.value[index] = funcionario.value
                fEdicao.value = {} as Funcionario
                funcionario.value = {} as Funcionario
            }            
        } else {
            lista.value.push(funcionario.value)
            funcionario.value = {} as Funcionario
        }
        ordenar()
    }
}

function ordenar() {
    if (ordem.value == 'N') {
        lista.value.sort((a,b) => a.nome.localeCompare(b.nome))
    } else if (ordem.value == 'C') {
        lista.value.sort((a,b) => a.cargo.localeCompare(b.cargo))
    } else {
        lista.value.sort((a,b) => a.salario - b.salario)
    }
}

function excluir(fun :Funcionario) {
    lista.value = lista.value.filter(f => f !== fun);
}

function validacao() {
    if (!funcionario.value.nome) {
        alert('Nome não pode ser vazio')
        return false
    }
    if (!funcionario.value.cargo) {
        alert('Cargo não pode ser vazio')
        return false
    }
    if (!funcionario.value.email || !funcionario.value.email.includes('@')) {
        alert('Email inválido')
        return false
    }
    if (lista.value.some(f => funcionario.value.email == f.email && f.email != fEdicao.value.email)) {
        alert('Email já cadastrado')
        return false
    }
    if (funcionario.value.salario <= 0) {
        alert('Salario tem que ser maior que zero')
        return false
    }
    return true

}

</script>

<template>
<div class="container">
    <div class="row">
        <div class="col">
            <form @submit.prevent="salvar">
                <div class="mb-3">
                    <label>Nome</label>
                    <input v-model="funcionario.nome" type="text" class="form-control">
                </div>
                <div class="mb-3">
                    <label>Email</label>
                    <input v-model="funcionario.email" type="email" class="form-control">
                </div>
                <div class="mb-3">
                    <label>Cargo</label>
                    <input v-model="funcionario.cargo" type="text" class="form-control">
                </div>
                <div class="mb-3">
                    <label>Salario</label>
                    <input v-model="funcionario.salario" type="number" class="form-control">
                </div>
                <select class="form-select mb-3" v-model="ordem" @change="ordenar">
                    <option value="N">Nome</option>
                    <option value="C">Cargo</option>
                    <option value="S">Salário</option>
                </select>
                <button type="submit" class="btn btn-primary">Salvar</button>
            </form>
        </div>
    </div>
    <table class="table">
        <thead>
            <tr>
                <th>Nome</th>
                <th>Email</th>
                <th>Cargo</th>
                <th>Salario</th>
                <th>Ações</th>
            </tr>
        </thead>
        <tbody>
            <tr v-for="fun in lista">
                <td>{{ fun.nome }}</td>
                <td>{{ fun.email }}</td>
                <td>{{ fun.cargo }}</td>
                <td>{{ fun.salario }}</td>
                <td>
                    <button @click="excluir(fun)" class="btn btn-danger">
                        Excluir
                    </button>
                    <button @click="editar(fun)" class="btn btn-warning">
                        Editar
                    </button>
                </td>
            </tr>
        </tbody>
    </table>
</div>
</template>

<style scoped></style>
