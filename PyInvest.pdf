import math
import random
import datetime
import statistics
import locale

locale.setlocale(locale.LC_ALL, 'pt_BR.UTF-8')

# Entradas
capital = float(input('Capital Inicial (R$): '))
aporte = float(input('Aporte mensal (R$): '))
meses = int(input('Prazo (meses): '))
cdi_anual = float(input('CDI Anual %: ')) / 100
perc_cdb = float(input('Percentual do CDI - CDB (%): ')) / 100
perc_lci = float(input('Percentual do CDI - LCI/LCA (%): ')) / 100
taxa_fii = float(input('Rentabilidade mensal do FII (%): ')) / 100
meta = float(input('Meta financeira (R$): '))

# Conversão CDI anual para mensal
cdi_mensal = math.pow((1 + cdi_anual), 1 / 12) - 1

# Total investido
total_investido = capital + (aporte * meses)

# CDB
taxa_cdb = cdi_mensal * perc_cdb
montante_cdb = (capital * math.pow((1 + taxa_cdb), meses)) + (aporte * meses)
lucro_cdb = montante_cdb - total_investido
montante_cdb_liquido = total_investido + (lucro_cdb * 0.85)

# LCI/LCA
taxa_lci = cdi_mensal * perc_lci
montante_lci = (capital * math.pow((1 + taxa_lci), meses)) + (aporte * meses)

# Poupança
taxa_poupanca = 0.005
montante_poupanca = (capital * math.pow((1 + taxa_poupanca), meses)) + (aporte * meses)

# FII
fii_base = (capital * math.pow((1 + taxa_fii), meses)) + (aporte * meses)

fii_1 = fii_base * (1 + random.uniform(-0.03, 0.03))
fii_2 = fii_base * (1 + random.uniform(-0.03, 0.03))
fii_3 = fii_base * (1 + random.uniform(-0.03, 0.03))
fii_4 = fii_base * (1 + random.uniform(-0.03, 0.03))
fii_5 = fii_base * (1 + random.uniform(-0.03, 0.03))

media_fii = statistics.mean([fii_1, fii_2, fii_3, fii_4, fii_5])
mediana_fii = statistics.median([fii_1, fii_2, fii_3, fii_4, fii_5])
desvio_padrao_fii = statistics.stdev([fii_1, fii_2, fii_3, fii_4, fii_5])

meta_atingida = media_fii >= meta

# Data
hoje = datetime.date.today()
data_resgate = hoje + datetime.timedelta(days=meses * 30)

# Barras
barra_cdb = '█' * int(montante_cdb_liquido / 1000)
barra_lci = '█' * int(montante_lci / 1000)
barra_poupanca = '█' * int(montante_poupanca / 1000)
barra_fii = '█' * int(media_fii / 1000)

# Relatório
print('=====================================')
print('\nPyInvest - Simulador de Investimentos')
print('=====================================')
print(f'Data da simulação: {hoje.strftime("%d/%m/%Y")}')
print(f'Data estimada de resgate: {data_resgate.strftime("%d/%m/%Y")}')
print('=====================================\n')

print(f'Total investido: {locale.currency(total_investido, grouping=True)}\n')

print('--- RESULTADOS FINANCEIROS ---')
print(f'CDB: {locale.currency(montante_cdb_liquido, grouping=True)}')
print(barra_cdb)
print()

print(f'LCI/LCA: {locale.currency(montante_lci, grouping=True)}')
print(barra_lci)
print()

print(f'Poupança: {locale.currency(montante_poupanca, grouping=True)}')
print(barra_poupanca)
print()

print(f'FII (média): {locale.currency(media_fii, grouping=True)}')
print(barra_fii)
print()

print('--- ESTATÍSTICAS FII ---')
print(f'Mediana: {locale.currency(mediana_fii, grouping=True)}')
print(f'Desvio padrão: {locale.currency(desvio_padrao_fii, grouping=True)}')
print()
print(f'Meta atingida? {meta_atingida}')
print('=====================================')