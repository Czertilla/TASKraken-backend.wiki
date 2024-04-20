# roles_router: APIRouter

```python
    roles = APIRouter(prefix="/role", tags=["roles"])
```

Роутер для управления, просмотра и редактирования ролей (должностей)

## get_role_page

```python
@roles.get("/{target_id}")
async def get_role_page(
    user: Annotated[UserORM, Depends(get_verified)],
    uow: RoleUOWDep,
    request: Annotated[SGetRolePageRequest, Depends()]
) -> SRoleInfo | SRolePage | SRoleCheckResponce:
```

Функция для получения страницы с информацией об роли
