# Config e Log

O arquivo `config.toml` é um arquivo de configuração projetado especificamente para o focalizador do telescópio Perkin-Elmer.

## Configuração geral [General]

Na seção _geral_ são colocadas as informações gerais da aplicação:

- **_title_**: O título da aplicação;
- **_name_**: Um nome legível para o controlador do foco;
- **_version_**: O número da versão da aplicação;
- **_description_**: Breve descrição da aplicação;
- **_startup_**: Flag booleana indicando se a aplicação deve ser iniciada automaticamente durante a inicialização do sistema.

## Configuração do dispositivo [Device]

Na seção _device_ são colocados parâmetros de configuração relacionados ao focador:

- **_absolute_**: Flag booleana indicando se o dispositivo usa posicionamento absoluto;
- **_device_name_**: Nome atribuído ao dispositivo;
- **_deviceID_**: Identificador único para o dispositivo (Gerado usando GUID);
- **_device_ip_**: Endereço IP do focalizador;
- **_router_ip_**: Endereço IP do roteador;
- **_device_port_**: Número da porta para comunicação com o dispositivo;
- **_encoder2microns_**: Fator de conversão de unidades de codificador para micrômetros;
- **_max_step_**: Valor máximo de passos para o focador;
- **_max_speed_**: Velocidade máxima para o focador;
- **_max_increment_**: Incremento máximo para o focador;
- **_tempcompavaiable_**: Flag booleana indicando se a compensação de temperatura está disponível;
- **_temp_comp_**: Flag booleana indicando se a compensação de temperatura está ativada;
- **_speed_security_**: 
- **_speedFactor_**:
- **_step_size_**: Tamanho do passo para o focador.

## Configuração de Rede [Network]

Na seção _network_ são colocados os parâmetros de configuração para a comunicação em rede:

- **_ip_address_**: Endereço IP para a aplicação;
- **_port_pub_**: Número da porta para a publicação de dados;
- **_port_rep_**: Número da porta para comandos;

## Configuração de Log [Logging]

Na seção _logging_ são colocadas as configurações para o registro de eventos:

- **_log_level_**: Nível de log;
- **_log_to_stdout_**: Flag booleana indicando se os logs devem ser exibidos no console;
- **_log_max_size_mb_**: Tamanho máximo dos arquivos de log em megabytes;
- **_log_num_keep_**: Quantidade de arquivos de log a serem mantidos.
