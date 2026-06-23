<script setup>
import { computed } from 'vue'
import { GraduationCap, Users, ExternalLink } from 'lucide-vue-next'

const props = defineProps({
  orientacoes: Object
})

const getOrientadoInfo = (item, tagBase) => {
  const db = item[`DADOS-BASICOS-DE-${tagBase}`] || item[`DADOS-BASICOS-DA-${tagBase}`] || {}
  const det = item[`DETALHAMENTO-DE-${tagBase}`] || item[`DETALHAMENTO-DA-${tagBase}`] || {}
  return {
    titulo: db['TITULO'] || db['TITULO-DO-TRABALHO'] || '',
    ano: db['ANO'] || '',
    nomeOrientado: det['NOME-DO-ORIENTADO'] || det['NOME-DO-ORIENTANDO'] || '',
    idLattes: det['NRO-ID-CNPQ'] || det['NUMERO-ID-ORIENTADO'] || '',
    instituicao: det['NOME-DA-INSTITUICAO'] || det['NOME-INSTITUICAO'] || '',
    curso: det['NOME-DO-CURSO'] || det['NOME-CURSO'] || ''
  }
}

const getOrientadoInfoIC = (item) => {
  const db = item['DADOS-BASICOS-DE-OUTRAS-ORIENTACOES-CONCLUIDAS'] || item['DADOS-BASICOS-DE-ORIENTACOES-CONCLUIDAS'] || {}
  const det = item['DETALHAMENTO-DE-OUTRAS-ORIENTACOES-CONCLUIDAS'] || item['DETALHAMENTO-DE-ORIENTACOES-CONCLUIDAS'] || {}
  return {
    titulo: db['TITULO'] || '',
    ano: db['ANO'] || '',
    nomeOrientado: det['NOME-DO-ORIENTADO'] || det['NOME-DO-ORIENTANDO'] || '',
    idLattes: det['NRO-ID-CNPQ'] || det['NUMERO-ID-ORIENTADO'] || '',
    instituicao: det['NOME-DA-INSTITUICAO'] || det['NOME-INSTITUICAO'] || '',
    curso: det['NOME-DO-CURSO'] || det['NOME-CURSO'] || ''
  }
}

// Ordena por ano decrescente e filtra itens sem título
const sortAndFilter = (lista, getInfoFn) => {
  return [...lista]
    .filter(item => !!getInfoFn(item).titulo)
    .sort((a, b) => (parseInt(getInfoFn(b).ano) || 0) - (parseInt(getInfoFn(a).ano) || 0))
}

const doutoradoConcluido = computed(() =>
  sortAndFilter(props.orientacoes.doutoradoConcluido || [], item => getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO'))
)
const doutoradoAndamento = computed(() =>
  sortAndFilter(props.orientacoes.doutoradoAndamento || [], item => getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO'))
)
const mestradoConcluido = computed(() =>
  sortAndFilter(props.orientacoes.mestradoConcluido, item => getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO'))
)
const posDocConcluido = computed(() =>
  sortAndFilter(props.orientacoes.posDocConcluido || [], item => getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO'))
)
const posDocAndamento = computed(() =>
  sortAndFilter(props.orientacoes.posDocAndamento || [], item => getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO'))
)
const icConcluida = computed(() =>
  sortAndFilter(props.orientacoes.icConcluida, item => getOrientadoInfoIC(item))
)

const temAlgumaOrientacao = computed(() =>
  doutoradoConcluido.value.length ||
  doutoradoAndamento.value.length ||
  mestradoConcluido.value.length ||
  posDocConcluido.value.length ||
  posDocAndamento.value.length ||
  icConcluida.value.length
)
</script>

<template>
  <div class="space-y-10 animate-in">

    <!-- Doutorado Concluído -->
    <section v-if="doutoradoConcluido.length">
      <div class="flex items-center justify-between mb-4">
        <h3 class="text-lg font-bold flex items-center gap-2"><GraduationCap class="text-purple-500" :size="20"/> Teses de Doutorado</h3>
        <span class="bg-purple-100 text-purple-700 px-3 py-1 rounded-full text-xs font-bold">{{ doutoradoConcluido.length }} concluídas</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in doutoradoConcluido" :key="'doc-'+idx" class="group bg-white border border-slate-200 hover:border-purple-300 transition-colors rounded-xl p-4 shadow-sm text-sm">
          <div class="flex items-start justify-between gap-3">
            <div class="flex-1 min-w-0">
              <h4 class="font-bold text-slate-800 leading-snug mb-1.5 group-hover:text-purple-700 transition-colors">
                {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').titulo }}
              </h4>
              <div class="flex flex-wrap items-center gap-2 text-slate-600">
                <a v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').idLattes"
                   :href="`https://lattes.cnpq.br/${getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').idLattes}`"
                   target="_blank" rel="noopener noreferrer"
                   class="font-medium text-blue-600 hover:text-blue-800 transition-colors flex items-center gap-1">
                  {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').nomeOrientado }}
                  <ExternalLink :size="12" />
                </a>
                <span v-else class="font-medium">{{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').nomeOrientado || 'Não informado' }}</span>
                <span class="font-bold text-slate-300">•</span>
                <span class="bg-purple-50 text-purple-600 px-2 py-0.5 rounded font-bold text-xs">
                  {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').ano }}
                </span>
              </div>
              <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').instituicao">
                {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').instituicao }} <span v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').curso"> • {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-DOUTORADO').curso }}</span>
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Doutorado Em Andamento -->
    <section v-if="doutoradoAndamento.length">
      <div class="flex items-center justify-between mb-4 border-t pt-6">
        <h3 class="text-lg font-bold flex items-center gap-2"><GraduationCap class="text-purple-400" :size="20"/> Teses de Doutorado (Em Andamento)</h3>
        <span class="bg-purple-50 text-purple-600 px-3 py-1 rounded-full text-xs font-bold">{{ doutoradoAndamento.length }} em andamento</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in doutoradoAndamento" :key="'doc-and-'+idx" class="group bg-slate-50 border border-slate-200 border-dashed hover:border-purple-300 transition-colors rounded-xl p-4 shadow-sm text-sm">
          <div class="flex items-start justify-between gap-3">
            <div class="flex-1 min-w-0">
              <h4 class="font-bold text-slate-800 leading-snug mb-1.5 group-hover:text-purple-700 transition-colors">
                {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').titulo || 'Título não informado' }}
              </h4>
              <div class="flex flex-wrap items-center gap-2 text-slate-600">
                <a v-if="getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').idLattes"
                   :href="`https://lattes.cnpq.br/${getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').idLattes}`"
                   target="_blank" rel="noopener noreferrer"
                   class="font-medium text-blue-600 hover:text-blue-800 transition-colors flex items-center gap-1">
                  {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').nomeOrientado }}
                  <ExternalLink :size="12" />
                </a>
                <span v-else class="font-medium">{{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').nomeOrientado || 'Não informado' }}</span>
                <span class="font-bold text-slate-300">•</span>
                <span class="bg-purple-100 text-purple-700 px-2 py-0.5 rounded font-bold text-xs">
                  Início: {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').ano }}
                </span>
              </div>
              <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').instituicao">
                {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').instituicao }} <span v-if="getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').curso"> • {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-DOUTORADO').curso }}</span>
              </p>
            </div>
          </div>
        </div>
      </div>
    </section>

    <!-- Mestrado Concluído -->
    <section v-if="mestradoConcluido.length">
      <div class="flex items-center justify-between mb-4 border-t pt-6">
        <h3 class="text-lg font-bold flex items-center gap-2"><GraduationCap class="text-indigo-500" :size="20"/> Dissertações de Mestrado</h3>
        <span class="bg-indigo-100 text-indigo-700 px-3 py-1 rounded-full text-xs font-bold">{{ mestradoConcluido.length }} concluídas</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in mestradoConcluido" :key="'mes-'+idx" class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm text-sm">
          <h4 class="font-bold text-slate-800 mb-1.5">{{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').titulo }}</h4>
          <div class="flex flex-wrap items-center gap-2 text-slate-600">
            <a v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').idLattes"
               :href="`https://lattes.cnpq.br/${getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').idLattes}`"
               target="_blank" rel="noopener noreferrer"
               class="font-medium text-blue-600 hover:text-blue-800 transition-colors flex items-center gap-1">
              {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').nomeOrientado }}
              <ExternalLink :size="12" />
            </a>
            <span v-else class="font-medium">{{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').nomeOrientado }}</span>
            <span class="font-bold text-slate-300">•</span>
            <span class="bg-indigo-50 text-indigo-600 px-2 py-0.5 rounded font-bold text-xs">
              {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').ano }}
            </span>
          </div>
          <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').instituicao">
            {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').instituicao }} <span v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').curso"> • {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-MESTRADO').curso }}</span>
          </p>
        </div>
      </div>
    </section>

    <!-- IC Concluída -->
    <section v-if="icConcluida.length">
      <div class="flex items-center justify-between mb-4 border-t pt-6">
        <h3 class="text-lg font-bold flex items-center gap-2"><Users class="text-blue-500" :size="20"/> Iniciação Científica</h3>
        <span class="bg-blue-100 text-blue-700 px-3 py-1 rounded-full text-xs font-bold">{{ icConcluida.length }} concluídas</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in icConcluida" :key="'ic-'+idx" class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm text-sm">
          <h4 class="font-bold text-slate-800 mb-1.5">{{ getOrientadoInfoIC(item).titulo }}</h4>
          <p class="text-slate-600 font-medium">{{ getOrientadoInfoIC(item).nomeOrientado }}
            <span class="bg-blue-50 text-blue-600 px-2 py-0.5 rounded font-bold text-xs ml-2">{{ getOrientadoInfoIC(item).ano }}</span>
          </p>
          <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfoIC(item).instituicao">
            {{ getOrientadoInfoIC(item).instituicao }} <span v-if="getOrientadoInfoIC(item).curso"> • {{ getOrientadoInfoIC(item).curso }}</span>
          </p>
        </div>
      </div>
    </section>

    <!-- Supervisão de Pós-Doutorado Concluída -->
    <section v-if="posDocConcluido.length">
      <div class="flex items-center justify-between mb-4 border-t pt-6">
        <h3 class="text-lg font-bold flex items-center gap-2"><Users class="text-fuchsia-500" :size="20"/> Supervisão de Pós-Doutorado</h3>
        <span class="bg-fuchsia-100 text-fuchsia-700 px-3 py-1 rounded-full text-xs font-bold">{{ posDocConcluido.length }} concluídas</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in posDocConcluido" :key="'pd-'+idx" class="bg-white border border-slate-200 rounded-xl p-4 shadow-sm text-sm">
          <h4 class="font-bold text-slate-800 mb-1.5">{{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').titulo }}</h4>
          <p class="text-slate-600 font-medium">{{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').nomeOrientado }}
            <span class="bg-fuchsia-50 text-fuchsia-600 px-2 py-0.5 rounded font-bold text-xs ml-2">
              {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').ano }}
            </span>
          </p>
          <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').instituicao">
            {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').instituicao }} <span v-if="getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').curso"> • {{ getOrientadoInfo(item, 'ORIENTACOES-CONCLUIDAS-PARA-POS-DOUTORADO').curso }}</span>
          </p>
        </div>
      </div>
    </section>

    <!-- Supervisão de Pós-Doutorado Em Andamento -->
    <section v-if="posDocAndamento.length">
      <div class="flex items-center justify-between mb-4 border-t pt-6">
        <h3 class="text-lg font-bold flex items-center gap-2"><Users class="text-fuchsia-400" :size="20"/> Supervisão de Pós-Doutorado (Em Andamento)</h3>
        <span class="bg-fuchsia-50 text-fuchsia-600 px-3 py-1 rounded-full text-xs font-bold">{{ posDocAndamento.length }} em andamento</span>
      </div>
      <div class="space-y-3 max-h-[500px] overflow-y-auto pr-2 scrollbar-thin">
        <div v-for="(item, idx) in posDocAndamento" :key="'pd-and-'+idx" class="bg-slate-50 border border-slate-200 border-dashed rounded-xl p-4 shadow-sm text-sm">
          <h4 class="font-bold text-slate-800 mb-1.5">{{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').titulo || 'Título não informado' }}</h4>
          <p class="text-slate-600 font-medium">{{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').nomeOrientado }}
            <span class="bg-fuchsia-100 text-fuchsia-700 px-2 py-0.5 rounded font-bold text-xs ml-2">
              Início: {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').ano }}
            </span>
          </p>
          <p class="text-slate-500 text-xs mt-1.5 font-medium" v-if="getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').instituicao">
            {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').instituicao }} <span v-if="getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').curso"> • {{ getOrientadoInfo(item, 'ORIENTACAO-EM-ANDAMENTO-DE-POS-DOUTORADO').curso }}</span>
          </p>
        </div>
      </div>
    </section>

    <div v-if="!temAlgumaOrientacao" class="text-slate-500 italic p-6 text-center border border-dashed rounded-xl bg-slate-50">
      Nenhuma orientação concluída registrada.
    </div>
  </div>
</template>
