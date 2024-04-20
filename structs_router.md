# structs_router: APIRouter

```python
structs_router = APIRouter(prefix="/struct", tags=["structures"])
```

Роутер для управления различными структурами. Предоставляет для API ряд функций (endpoints)

## regist_organization

@roles.get("/{target_id}")

asyncdefget_role_page(

    user: Annotated[UserORM, Depends(get_verified)],

    uow: RoleUOWDep,

    request: Annotated[SGetRolePageRequest, Depends()]

) -> SRoleInfo | SRolePage | SRoleCheckResponce:

```python
@structs_router.post("/regist")
async def regist_organization(
    user: Annotated[UserORM, Depends(get_verified_user)],
    uow: StructUOWDep,
    organization_blank: SRegistOrganization = Depends()
)-> SRegistOrgResponse:
```

Регистрация организации. Автоматически создает должность генерального директора. Автоматически назначает на эту должность пользователя, создавшего запрос на регистацию. Бизнес-логика реализована в методе [regist_organization]() Сервиса [StructureService]()

*Необходим **верифицированный** аккаунт*

| параметр   | Описание                                                                                                                                                                                                         |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| user               | модель класса[UserORM](), автоматически заполняется с помощью [fastapi_users]()                                                                                                    |
| uow                | Автоматически определяемым объект класса[StructUOW ]()для работы с Репозиториями, необходимыми для регистрации организации |
| organization_blank | Данные из формы регистрации организации. Соответсвуют схеме [SRegistOrganization]()                                                                                    |
