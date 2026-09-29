openapi: 3.0.3
info:
  title: API de Ideación Colectiva (CIS)
  description: Documentación API-First para la plataforma CIS (Fases 1 y 2).
  version: 1.0.0
servers:
  - url: http://localhost:8080
    description: Servidor Local
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    UserResponse:
      type: object
      properties:
        id:
          type: string
          format: uuid
        name:
          type: string
        login:
          type: string
    StatsUserVotes:
      type: object
      properties:
        userId:
          type: string
          format: uuid
        userName:
          type: string
        totalVotesCast:
          type: integer
          description: Cantidad total de votos emitidos por este usuario
    StatsIdeaVotes:
      type: object
      properties:
        ideaId:
          type: string
          format: uuid
        title:
          type: string
        totalVotes:
          type: integer
    StatsTopicVotes:
      type: object
      properties:
        topicId:
          type: string
          format: uuid
        title:
          type: string
        totalVotes:
          type: integer
    IdeaVoteDetail:
      type: object
      properties:
        ideaId:
          type: string
          format: uuid
        upvotes:
          type: integer
        downvotes:
          type: integer
        totalScore:
          type: integer

security:
  - bearerAuth: []

paths:
  # ==========================================
  # FASE 2: ESTADÍSTICAS Y VOTOS (NUEVO)
  # ==========================================
  /api/stats/user/votes:
    get:
      summary: Usuarios con más y menos votos
      description: Obtiene la lista de usuarios ordenados por la cantidad de votos que han emitido en la plataforma.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: Estadísticas obtenidas exitosamente.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsUserVotes'

  /api/stats/ideas/votes:
    get:
      summary: Ideas con más y menos votos
      description: Obtiene la lista de ideas ordenadas por su cantidad total de votos.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: Estadísticas obtenidas exitosamente.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsIdeaVotes'

  /api/stats/topics/votes:
    get:
      summary: Tópicos con más y menos votos
      description: Obtiene la lista de tópicos ordenados por la cantidad total de votos recibidos en sus ideas.
      tags:
        - Estadísticas (Fase 2)
      responses:
        '200':
          description: Estadísticas obtenidas exitosamente.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/StatsTopicVotes'

  /api/ideas/{ideaId}/votes:
    get:
      summary: Detalle de votos de una Idea
      description: Obtiene la cantidad de votos positivos y negativos para una idea en particular.
      tags:
        - Votos (Fase 2)
      parameters:
        - name: ideaId
          in: path
          required: true
          schema:
            type: string
            format: uuid
      responses:
        '200':
          description: Detalle de votos obtenido exitosamente.
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/IdeaVoteDetail'
        '404':
          description: Idea no encontrada.

  # ==========================================
  # FASE 1: USUARIOS Y AUTENTICACIÓN
  # ==========================================
  /api/users:
    get:
      summary: Obtener todos los usuarios
      tags:
        - Usuarios (Fase 1)
      responses:
        '200':
          description: Lista de usuarios
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/UserResponse'
    post:
      summary: Crear un usuario
      tags:
        - Usuarios (Fase 1)
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                name:
                  type: string
                login:
                  type: string
                password:
                  type: string
      responses:
        '201':
          description: Usuario creado

  /api/auth/login:
    post:
      summary: Iniciar sesión
      tags:
        - Autenticación (Fase 1)
      security: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                login:
                  type: string
                password:
                  type: string
      responses:
        '200':
          description: Token JWT generado
          content:
            application/json:
              schema:
                type: object
                properties:
                  token:
                    type: string